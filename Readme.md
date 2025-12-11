# 📘🚀 EKS Bootstrap Guide (AWS CLI, Terraform, kubectl, Ingress‑NGINX, cert‑manager)

**🖥️ Tested on**: Ubuntu 24.04
**🌍 Region**: `us-east-1`
**☸️ Cluster name**: `nakodtech-cluster`

---

## 🟦 1) Install AWS CLI v2

```bash
cd ~
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt update && sudo apt install -y unzip
unzip awscliv2.zip
sudo ./aws/install
aws --version

# Configure credentials (Access Key, Secret, region, output)
aws configure
```

👉 _Tip: To update later, run:_ `sudo ./aws/install --update`.

---

## 🟩 2) Install Terraform (HashiCorp APT repo)

```bash
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl

curl -fsSL https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt-get update && sudo apt-get install -y terraform
terraform -version
```

⚠️ _If provider versions cause errors, run:_

```bash
terraform init -upgrade
```

---

## 🟧 3) Provision infra with Terraform

From your project directory:

```bash
terraform init
terraform apply --auto-approve
```

Make sure any required variables are set before applying.

---

## 🟪 4) Install kubectl (latest stable version)

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

---

## 🟨 5) Generate kubeconfig for EKS

```bash
aws eks --region us-east-1 update-kubeconfig --name nakodtech-cluster

kubectl get nodes
```

---

## 🟥 6) Install Ingress‑NGINX controller (v1.13.2)

```bash
kubectl apply -f \
  https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.13.2/deploy/static/provider/cloud/deploy.yaml

kubectl -n ingress-nginx rollout status deploy/ingress-nginx-controller

kubectl -n ingress-nginx get pods
kubectl -n ingress-nginx get svc ingress-nginx-controller
```

📌 _Wait for the Service to receive an EXTERNAL-IP/hostname._

---

## 🟦 7) Install cert‑manager (v1.19.0)

```bash
kubectl apply -f \
  https://github.com/cert-manager/cert-manager/releases/download/v1.19.0/cert-manager.yaml

kubectl -n cert-manager rollout status deploy/cert-manager
kubectl -n cert-manager rollout status deploy/cert-manager-cainjector
kubectl -n cert-manager rollout status deploy/cert-manager-webhook

kubectl -n cert-manager get pods
```

✨ Optional: configure a ClusterIssuer + TLS Ingress.

---

## 🧪 8) Quick Verification Cheatsheet

```bash
kubectl get nodes -o wide

kubectl -n ingress-nginx get svc ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'; echo

kubectl -n cert-manager get deploy -o wide
```

## 📦 **Install HELM**

```bash
sudo apt update && sudo apt upgrade -y
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

📌 Control the version:

```bash
wget https://get.helm.sh/helm-v3.14.0-linux-amd64.tar.gz
tar -zxvf helm-v3.14.0-linux-amd64.tar.gz
sudo mv linux-amd64/helm /usr/local/bin/helm
helm version
```

📘 [Helm Install Docs](https://helm.sh/docs/intro/install/)

## 🛠️ 9) Troubleshooting Tips

- ❌ _ingress-nginx URL typos_: ensure no extra space or slash before `https://`
- 🌐 _No EXTERNAL-IP_: verify public subnets + IGW route
- 🔄 _Terraform provider lock issues_: `terraform init -upgrade`
- 🔐 _AWS auth issues_: run `aws sts get-caller-identity`

---

🎉 **Done! Your EKS environment (`nakodtech-cluster`) is fully set up with AWS CLI, Terraform, kubectl, Ingress‑NGINX, and cert‑manager.**
