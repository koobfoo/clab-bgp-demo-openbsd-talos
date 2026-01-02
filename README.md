# BGP & Gateway API Lab: Containerlab, OpenBSD, and Talos Linux (Kubernetes)

This project demonstrates a BGP peering setup between **Talos Linux** workers (with **Cilium**) and an **OpenBSD** router, all orchestrated by **Containerlab**.

## Overview

The goal of this lab is to use **Containerlab** to orchestrate a hybrid network environment for demonstrating **Kubernetes Gateway API (GAPI)** integration with **Cilium** and **OpenBSD**. By establishing BGP peering between **Talos Linux** workers and an external OpenBSD router, we enable the dynamic announcement of LoadBalancer IPs assigned by the Gateway API and utilize **Equal-Cost Multi-Path (ECMP)** for high-availability load balancing across the cluster nodes.

## Architecture

![Network Topology Diagram](bgp-lab.png)

## Prerequisites

- [containerlab](https://containerlab.dev/install/)
- [Docker](https://docs.docker.com/get-docker/)
- [talosctl](https://docs.siderolabs.com/omni/getting-started/how-to-install-talosctl)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [helm](https://helm.sh/docs/intro/install/)

### Building the OpenBSD Image

The OpenBSD node runs as a VM inside a container using [`vrnetlab`](https://github.com/srl-labs/vrnetlab). You need to build the image locally:

```bash
git clone https://github.com/srl-labs/vrnetlab.git
cd vrnetlab/openbsd
make download
make
```

Verify the image is available:
```bash
docker images | grep openbsd
# vrnetlab/openbsd_openbsd:7.8   ...   699MB
```

## Topology Details

- **ASN:** 65432 (Internal BGP)
- **Cilium LoadBalancer Pool:** `172.16.20.240/28`
- **Data-Plane Network:**
  - `172.16.1.0/24`: Node Management Network (OpenBSD Gateway: `.254`)
  - `10.244.0.0/16`: Cilium Pod Network (Internal)
  - `172.16.20.240/28`: Cilium LoadBalancer IP Pool (External/Advertised)

## Deployment Steps

### 0. Clone the Repository
```bash
git clone https://github.com/koobfoo/clab-bgp-demo-openbsd-talos.git
cd clab-bgp-demo-openbsd-talos
```

### 1. Preparation
Create external bridge and necessary directories:
```bash
# Create host bridge for the data-plane
sudo ip link add bgp-demo-br0 type bridge
sudo ip link set bgp-demo-br0 up

# Create persistent data dirs
mkdir -p data/{c1,w1,w2,w3}/{run,system,tmp,state,var,cni,kube,kube-libexec,opt}
```

### 2. Deploy Topology
```bash
clab deploy
```

**Note:** After deployment, capture the management IPs from the table and set your environment variables:
```bash
# Example IPs (replace with your actual output)
export OPENBSD="172.20.20.5"
export TALOS_C1="172.20.20.2"
export TALOS_W1="172.20.20.3"
export TALOS_W2="172.20.20.6"
export TALOS_W3="172.20.20.4"
```

### 3. Configure OpenBSD Router

Login to the router via SSH (Password: `admin`):
```bash
ssh admin@$OPENBSD
```

Once logged in, configure the data-plane interface, NAT, and BGP manually:
```bash
# 1. Configure interface and forwarding (as root)
ifconfig vio1 172.16.1.254 netmask 255.255.255.0 up
sysctl net.inet.ip.forwarding=1

# 2. Setup NAT using pf.conf
cat <<EOF > /tmp/pf.conf
#       \$OpenBSD: pf.conf,v 1.55 2017/12/03 20:40:04 sthen Exp \$
#
# See pf.conf(5) and /etc/examples/pf.conf

ext_if = "vio0"
int_if = "vio1"

internal_net = "172.16.1.0/24"
cilium_lb_pool = "172.16.20.0/24"

# NAT Rules
match out on \$ext_if from \$internal_net to any nat-to (\$ext_if)
match out on \$ext_if from \$cilium_lb_pool to any nat-to (\$ext_if)

set skip on lo

block return
pass

# By default, do not permit remote connections to X11
block return in on ! lo0 proto tcp to port 6000:6010

# Port build user does not need network
block return out log proto {tcp udp} user _pbuild
EOF

pfctl -f /tmp/pf.conf

# 3. Setup BGP using bgpd.conf
cat <<EOF > /tmp/bgpd.conf
AS 65432
router-id 172.16.0.0

group "talos-nodes" {
    remote-as 65432
    neighbor 172.16.1.11
    neighbor 172.16.1.12
    neighbor 172.16.1.13
}

allow from group "talos-nodes"
EOF

bgpd -f /tmp/bgpd.conf
```

### 4. Configure Talos Cluster
Apply machine configs with explicit patches for each node's static IP:
```bash
# Generate base configs
talosctl gen config bgp-demo https://$TALOS_C1:6443

# Apply with specific network patches
talosctl apply-config --insecure --nodes $TALOS_C1 --file controlplane.yaml --config-patch @files/talos-c1-patch.yaml
talosctl apply-config --insecure --nodes $TALOS_W1 --file worker.yaml --config-patch @files/talos-w1-patch.yaml
talosctl apply-config --insecure --nodes $TALOS_W2 --file worker.yaml --config-patch @files/talos-w2-patch.yaml
talosctl apply-config --insecure --nodes $TALOS_W3 --file worker.yaml --config-patch @files/talos-w3-patch.yaml

talosctl bootstrap --nodes $TALOS_C1 --endpoints $TALOS_C1 --talosconfig=./talosconfig

# View the dashboard and wait until KUBELET, APISERVER, CONTROLLER-MANAGER and SCHEDULER are healthy
talosctl dashboard --nodes $TALOS_C1 --endpoints $TALOS_C1 --talosconfig=./talosconfig
```

### 5. Verify Cluster Connectivity
Before installing Cilium, extract the kubeconfig and ensure all nodes have joined the cluster. Note that they will be `NotReady` until the CNI (Cilium) is installed:

```bash
# Extract the internal kubeconfig
talosctl kubeconfig ./talos-kubeconfig --nodes $TALOS_C1 --endpoints $TALOS_C1 --talosconfig=./talosconfig
export KUBECONFIG=./talos-kubeconfig

# Check node status
kubectl get nodes
```

**Expected Output (Pre-CNI):**
```text
NAME       STATUS     ROLES           AGE   VERSION
talos-c1   NotReady   control-plane   2m    v1.35.0
talos-w1   NotReady   <none>          2m    v1.35.0
talos-w2   NotReady   <none>          2m    v1.35.0
talos-w3   NotReady   <none>          2m    v1.35.0
```

### 6. Install Gateway API and Cilium

Cilium requires the standard Gateway API CRDs to be present before its gateway controller can function.

```bash
# 1. Install standard Gateway API CRDs
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_gatewayclasses.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_gateways.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_httproutes.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_referencegrants.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml

# 2. Install Cilium via Helm
helm repo add cilium https://helm.cilium.io/
helm repo update
helm install \
    cilium \
    cilium/cilium \
    --version 1.18.5 \
    --namespace kube-system \
    --set ipam.mode=kubernetes \
    --set kubeProxyReplacement=true \
    --set securityContext.capabilities.ciliumAgent="{CHOWN,KILL,NET_ADMIN,NET_RAW,IPC_LOCK,SYS_ADMIN,SYS_RESOURCE,DAC_OVERRIDE,FOWNER,SETGID,SETUID}" \
    --set securityContext.capabilities.cleanCiliumState="{NET_ADMIN,SYS_ADMIN,SYS_RESOURCE}" \
    --set cgroup.autoMount.enabled=false \
    --set cgroup.hostRoot=/sys/fs/cgroup \
    --set k8sServiceHost=localhost \
    --set k8sServicePort=7445 \
    --set bgpControlPlane.enabled=true \
    --set=gatewayAPI.enabled=true \
    --set=gatewayAPI.enableAlpn=true \
    --set=gatewayAPI.enableAppProtocol=true

# 3 Wait for Cilium and core services to be fully Ready
kubectl wait --for=condition=Ready pod --all -n kube-system --timeout=300s
pod/cilium-c4pt6 condition met
pod/cilium-envoy-j7ww9 condition met
pod/cilium-envoy-kr24c condition met
pod/cilium-envoy-nxnbp condition met
pod/cilium-envoy-rmgmj condition met
pod/cilium-fwzx5 condition met
pod/cilium-nwfq6 condition met
pod/cilium-operator-7d5d854cb5-lz4mr condition met
pod/cilium-operator-7d5d854cb5-sdcsd condition met
pod/cilium-w94j9 condition met
pod/coredns-7859998f6-885cf condition met
pod/coredns-7859998f6-d6fbt condition met
pod/kube-apiserver-talos-c1 condition met
pod/kube-controller-manager-talos-c1 condition met
pod/kube-scheduler-talos-c1 condition met
```

### 7. Enable BGP Peering (Workers Only)
Label only the worker nodes and set the BGP neighbor label:
```bash
# Label nodes for the BGP policy
kubectl label nodes -l '!node-role.kubernetes.io/control-plane' bgp=active

# Apply BGP v2 configuration and IP Pool
kubectl apply -f files/cilium-ip-pool.yaml
kubectl apply -f files/cilium-bgp-v2.yaml

# Create Gateway API gateway and advertise IP pool address
kubectl apply -f files/cilium-gateway.yaml
```

## Verification

### Check BGP Sessions on OpenBSD
```bash
bgpctl show summary
Neighbor                   AS    MsgRcvd    MsgSent  OutQ Up/Down  State/PrfRcvd
172.16.1.11             65432          5          2     0 00:00:26      2
172.16.1.12             65432          5          2     0 00:00:26      2
172.16.1.13             65432          5          2     0 00:00:27      2
```

### Check Routes (Learned via BGP for ECMP)
```bash
bgpctl show rib
flags: * = Valid, > = Selected, I = via IBGP, A = Announced,
       S = Stale, E = Error, F = Filtered, L = Leaked
origin validation state: N = not-found, V = valid, ! = invalid
aspa validation state: ? = unknown, V = valid, ! = invalid
origin: i = IGP, e = EGP, ? = Incomplete

flags  vs destination          gateway          lpref   med aspath origin
I*>   N-? 10.244.0.0/24        172.16.1.12       100     0 i
I*>   N-? 10.244.1.0/24        172.16.1.13       100     0 i
I*>   N-? 10.244.3.0/24        172.16.1.11       100     0 i
I*>   N-? 172.16.20.240/32     172.16.1.11       100     0 i
I*m   N-? 172.16.20.240/32     172.16.1.12       100     0 i
I*m   N-? 172.16.20.240/32     172.16.1.13       100     0 i
```
**Proof of ECMP:** You should see multiple gateways (`172.16.1.11`, `.12`, `.13`) for the same destination IP. This confirms the OpenBSD router is load-balancing traffic across all worker nodes.

## Cleanup
```bash
clab destroy
sudo rm -rf ./data
rm controlplane.yaml worker.yaml talosconfig talos-kubeconfig
sudo ip link del bgp-demo-br0
```

---

## Beyond the Basics (Further Investigations)

While the default setup provides **High Availability via ECMP** for Gateway API, you can experiment with:

- **Direct Pod Reachability**: By exporting the Pod CIDRs via BGP (`exportPodCIDR: true`), the OpenBSD router gains direct routes to individual Pods. This allows external systems to talk directly to Pod IPs, bypassing Services or NAT.
- **Service-specific Advertisements**: Use standard communities to control how specific services are advertised to different upstream neighbors.
- **Multi-cluster Routing**: Peer multiple clusters to the same OpenBSD core to enable seamless "ClusterMesh" routing without complex VPN overlays.
