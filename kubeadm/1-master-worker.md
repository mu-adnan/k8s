# Kubernetes Cluster Provisioning using Kubeadm

## Overview
This runbook provides step-by-step instructions to provision a Kubernetes cluster using kubeadm with one master (control plane) node and one or more worker nodes.

## Prerequisites
- A compatible Linux host. The Kubernetes project provides generic instructions for Linux distributions based on Debian and Red Hat, and those distributions without a package manager.
- 2 GB or more of RAM per machine (any less will leave little room for your apps).
- 2 CPUs or more for control plane machines.
- Full network connectivity between all machines in the cluster (public or private network is fine).
- Unique hostname, MAC address, and product_uuid for every node.
- Certain ports are open on your machines.
- Also, following ports should be allowed for master and worker nodes.

![alt text](images/image.png)
![alt text](images/image-1.png)

**References:**
[Prerequisites](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#before-you-begin),
[Ports and Protocols](https://kubernetes.io/docs/reference/networking/ports-and-protocols/)

## Architecture
- **Master Node**: Control plane components (API server, scheduler, controller manager, etcd, cni-plugin)
- **Worker Node(s)**: Run application workloads

---

## Step 1: Prepare All Nodes (Master + Workers)

### 1.1 Update System Packages
```bash
sudo apt update && sudo apt upgrade -y
```

### 1.2 Disable Swap
Kubernetes requires swap to be disabled.
```bash
sudo swapoff -a
# To persist when node rebooted make sure swap is disabled in config files like /etc/fstab, systemd.swap
sed -e '/swap/ s/^#*/#/' -i /etc/fstab   # Comment the correct mounting point
systemctl mask swap.target               # Completely disabled
```
**References:**
[Disable swap](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#swap-configuration)

### 1.3 Load Required Kernel Modules
This is for iptables to see bridged traffic on all the nodes.

**overlay**: Kernel module used for overlay filesystems, which is important for container storage and networking in Kubernetes.

**br_netfilter**: Kernel module that allows bridge network traffic to be processed by iptables. Needed for Kubernetes networking.

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# modprobe <module> loads a kernel module immediately without reboot.
sudo modprobe overlay
sudo modprobe br_netfilter
```

### 1.4 Configure Sysctl Parameters
Ensures that IPv4 traffic on Linux bridges is passed through iptables rules. Required for Kubernetes networking to filter/route traffic properly. Also enables packet forwarding between network interfaces required for routing traffic between pods and external networks.

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Reads all config files under /etc/sysctl.d/ (including the one we just created) and applies the settings immediately.
sudo sysctl --system
```

Verify settings:
```bash
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward
```

### 1.5 Install Container Runtime (containerd)

```bash
curl -LO https://github.com/containerd/containerd/releases/download/v2.2.1/containerd-2.2.1-linux-amd64.tar.gz
sudo tar Cxzvf /usr/local containerd-2.2.1-linux-amd64.tar.gz

# Download containerd.service unit file
curl -LO https://raw.githubusercontent.com/containerd/containerd/main/containerd.service
sudo mkdir -p /usr/local/lib/systemd/system/
sudo mv containerd.service /usr/local/lib/systemd/system/

# Enable SystemdCgroup
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config.toml

# Restart and enable containerd
sudo systemctl daemon-reload
sudo systemctl enable --now containerd

# Install runc
curl -LO https://github.com/opencontainers/runc/releases/download/v1.4.0/runc.amd64
sudo install -m 755 runc.amd64 /usr/local/sbin/runc
```

**Installing crictl (optional):**
```bash
VERSION="v1.30.0" # check latest version in /releases page
curl -L https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-${VERSION}-linux-amd64.tar.gz --output crictl-${VERSION}-linux-amd64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-amd64.tar.gz

# Configure crictl to use containerd
cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```
**References:**

[Installing Containerd](https://github.com/containerd/containerd/blob/main/docs/getting-started.md),
[Configure Cgroup](https://kubernetes.io/docs/setup/production-environment/container-runtimes/#containerd),
[Install runc](https://github.com/opencontainers/runc/releases),
[Installing crictl](https://github.com/kubernetes-sigs/cri-tools/blob/master/docs/crictl.md), [Configure crictl to use with containerd](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-runtime)

### 1.6 Install Kubeadm, Kubelet, and Kubectl

**For Ubuntu/Debian:**

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

**Reference:**
[Installing kubeadm, kubelet, kubectl](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl)

---

## Step 2: Initialize Master Node

### 2.1 Initialize Kubernetes Control Plane
Run this only on the **master node**:

```bash
sudo kubeadm init --pod-network-cidr=10.1.1.0/24 --apiserver-advertise-address <IP address of the Master node>
```

**Options:**
- `--pod-network-cidr`: Pod network CIDR
- `--apiserver-advertise-address`: Master node IP address

**Save the output!** It contains the join command for worker nodes.

Example output:
```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>
```

### 2.2 Configure kubectl for Regular User
```bash
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 2.3 Verify Master Node Status
```bash
kubectl get nodes
kubectl get pods -A
```

The master node will be in `NotReady` state until a network plugin is installed.

---

## Step 3: Install Pod Network Add-on (CNI)

Choose any network plugin to install. Here we are using Cilium.

### 3.0 Cilium Installation
```bash
# Install cilium cli
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}

# Install cilium
cilium install --version 1.18.6
```

### 3.1 Verify Network Plugin
Verify installation by running `cilium status`. You should get the following output:

![alt text](images/image-3.png)

Also, verify nodes status:
```bash
kubectl get pods -n kube-system
kubectl get nodes
```

Wait for the master node to become `Ready`.

---

## Step 4: Join Worker Nodes to the Cluster

### 4.1 Get Join Command (if lost)
On the **master node**:
```bash
kubeadm token create --print-join-command
```

### 4.2 Join Worker Node
On each **worker node**, run the join command from Step 2.1:
```bash
sudo kubeadm join <MASTER_IP>:6443 --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>
```

### 4.3 Verify Worker Nodes
On the **master node**:
```bash
kubectl get nodes
```

All nodes should show `Ready` status.

---

## Step 5: Verify Cluster Installation

### 5.1 Check Cluster Info
```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

![alt text](images/image-4.png)

### 5.2 Deploy Test Application
```bash
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=NodePort
kubectl get pods
kubectl get svc nginx
```

Access the nginx service:
```bash
curl http://<WORKER_NODE_IP>:<NODE_PORT>
```

![alt text](images/image-2.png)

### 5.3 Clean Up Test
```bash
kubectl delete deployment nginx
kubectl delete service nginx
```

---

## Troubleshooting

### Issue: Nodes stuck in NotReady state
**Solution:**
- Check CNI plugin installation: `kubectl get pods -n kube-system`
- Check kubelet logs: `sudo journalctl -u kubelet -f`

### Issue: Pods stuck in Pending state
**Solution:**
- Check node resources: `kubectl describe nodes`
- Check pod events: `kubectl describe pod <POD_NAME>`

### Issue: Join command fails
**Solution:**
- Verify network connectivity between nodes
- Check firewall rules
- Ensure time is synchronized: `sudo apt install ntp`
- Generate new token: `kubeadm token create --print-join-command`

### Issue: Unable to connect to API server
**Solution:**
- Verify API server is running: `kubectl get pods -n kube-system`
- Check kubeconfig: `cat ~/.kube/config`
- Restart kubelet: `sudo systemctl restart kubelet`

---

## Reset/Cleanup Commands

### Remove Node from Cluster
On master:
```bash
kubectl drain <NODE_NAME> --ignore-daemonsets --delete-emptydir-data
kubectl delete node <NODE_NAME>
```

On worker node:
```bash
sudo kubeadm reset
sudo rm -rf /etc/cni/net.d
sudo rm -rf $HOME/.kube/config
```

### Reset Master Node
```bash
sudo kubeadm reset
sudo rm -rf /etc/cni/net.d
sudo rm -rf $HOME/.kube/config
```

---

## Quick Reference

### Kubeadm Commands
- Initialize cluster: `kubeadm init`
- Join cluster: `kubeadm join`
- Reset node: `kubeadm reset`
- Create token: `kubeadm token create`
- List tokens: `kubeadm token list`
- Upload certificates: `kubeadm init phase upload-certs`

### Kubectl Commands
- Get nodes: `kubectl get nodes`
- Get pods: `kubectl get pods -A`
- Describe node: `kubectl describe node <NODE_NAME>`
- Get cluster info: `kubectl cluster-info`
- View logs: `kubectl logs <POD_NAME>`

---

**Last Updated**: January 2026  
**Kubernetes Version**: v1.35
