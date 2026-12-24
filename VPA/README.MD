# Download kubectl
curl -LO https://dl.k8s.io/release/v1.37.3/bin/linux/amd64/kubectl

# Download checksum
curl -LO https://dl.k8s.io/release/v1.37.3/bin/linux/amd64/kubectl.sha256

# Verify download
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# Install
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify
kubectl version

=================================================
cd ~

# Clone the official Kubernetes autoscaler repository
git clone --branch vpa-release-1.8 \
  --single-branch \
  https://github.com/kubernetes/autoscaler.git

# Enter VPA directory
cd autoscaler/vertical-pod-autoscaler

# Install VPA components
./hack/vpa-up.sh


# Check VPA CRD
kubectl get crd | grep verticalpodautoscaler

# Check VPA components
kubectl get pods -n kube-system | grep vpa

# Check VPA deployments
kubectl get deployments -n kube-system | grep vpa