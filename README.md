
# 🚀 End-to-End MLflow Setup on AWS EKS with RDS PostgreSQL & S3

This repository documents a **production-grade, end-to-end MLflow setup** using:

- Amazon EKS (Kubernetes)
- Amazon RDS PostgreSQL (backend store)
- Amazon S3 (artifact store)
- EC2 as a client/admin machine
- IAM Roles & Policies (including IRSA)
- Kubernetes Service (LoadBalancer)

This setup is suitable for **real-world ML experiment tracking and model management**.

---

## 🧭 Architecture Overview

```

EC2 (Client / Admin)
├── IAM Role (Admin permissions)
├── awscli / eksctl / kubectl
│
├── Create S3 bucket (MLflow artifacts)
├── Create IAM Policy (S3 access)
├── Create EKS cluster
├── Create RDS PostgreSQL
├── Create IRSA (IAM Role for MLflow Pod)
├── Deploy MLflow on EKS
└── Expose MLflow via LoadBalancer

```

---

## 🔐 Phase 1: IAM Role for EC2 (Client Machine)

### Purpose
The EC2 instance will be used to:
- Create/manage EKS
- Create/manage RDS
- Create IAM policies & roles
- Deploy Kubernetes manifests

### Steps (AWS Console)

1. Go to **IAM → Roles → Create role**
2. Trusted entity: **AWS service**
3. Use case: **EC2**
4. Attach permissions (Learning / Lab):
```

AdministratorAccess

```
5. Role name:
```

EKS-EC2-Client-Role

````
6. Create role
7. Attach this role to your EC2 instance:
- EC2 → Instance → Actions → Security → Modify IAM role

### Verify from EC2
```bash
aws sts get-caller-identity
````

---

## 🖥️ Phase 2: EC2 Client Setup

### Install required tools

```bash
sudo yum update -y
sudo yum install -y git unzip
```

#### AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
```

#### kubectl

```bash
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.29.0/2024-01-04/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

#### eksctl

```bash
curl -sL https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz | tar xz
sudo mv eksctl /usr/local/bin
```

Verify:

```bash
aws --version
kubectl version --client
eksctl version
```

---

## 🪣 Phase 3: Create S3 Bucket (MLflow Artifacts)

> ⚠️ Must be created **before** deploying MLflow

```bash
aws s3 mb s3://mlflow-artifacts-prod --region ap-northeast-1
```

(Optional but recommended)

```bash
aws s3api put-bucket-versioning \
  --bucket mlflow-artifacts-prod \
  --versioning-configuration Status=Enabled
```

---

## 🔐 Phase 4: IAM Policy for S3 (MLflow)

Create a new IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": [
        "arn:aws:s3:::mlflow-artifacts-prod",
        "arn:aws:s3:::mlflow-artifacts-prod/*"
      ]
    }
  ]
}
```

Policy name:

```
MLflow-S3-Policy
```

---

## ☸️ Phase 5: Create EKS Cluster

```bash
eksctl create cluster \
  --name mlflow-cluster \
  --region ap-northeast-1 \
  --nodegroup-name ng-1 \
  --node-type t3.medium \
  --nodes 2
```

Configure kubeconfig:

```bash
aws eks update-kubeconfig \
  --region ap-northeast-1 \
  --name mlflow-cluster
```

Verify:

```bash
kubectl get nodes
```

---

## 🛢️ Phase 6: Create RDS PostgreSQL

### Recommended Settings

* Engine: PostgreSQL 15
* DB name: `mlflow`
* Username: `mlflow`
* Public access: ❌ NO
* VPC: Same as EKS
* Subnets: Private
* Storage: gp3 (20GB)

### Security Group (Critical)

Inbound rule:

```
PostgreSQL | Port 5432 | Source: EKS Node Security Group
```

Save the RDS endpoint:

```
mlflow-prod.xxxxx.ap-northeast-1.rds.amazonaws.com
```

---

## 🔑 Phase 7: Kubernetes Secret (DB Credentials)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mlflow-db-secret
type: Opaque
stringData:
  DB_USER: mlflow
  DB_PASSWORD: strongpassword
  DB_NAME: mlflow
  DB_HOST: mlflow-prod.xxxxx.ap-northeast-1.rds.amazonaws.com
```

```bash
kubectl apply -f secret.yaml
```

---

## 🔐 Phase 8: IRSA (IAM Role for MLflow Pod)

```bash
eksctl create iamserviceaccount \
  --name mlflow-sa \
  --namespace default \
  --cluster mlflow-cluster \
  --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/MLflow-S3-Policy \
  --approve
```

Verify:

```bash
kubectl get sa mlflow-sa -o yaml
```

---

## 🚀 Phase 9: Deploy MLflow on EKS

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mlflow
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mlflow
  template:
    metadata:
      labels:
        app: mlflow
    spec:
      serviceAccountName: mlflow-sa
      containers:
      - name: mlflow
        image: ghcr.io/mlflow/mlflow:v3.6.0
        command: ["mlflow"]
        args:
          - server
          - "--backend-store-uri"
          - "postgresql://$(DB_USER):$(DB_PASSWORD)@$(DB_HOST):5432/$(DB_NAME)"
          - "--default-artifact-root"
          - "s3://mlflow-artifacts-prod"
          - "--host"
          - "0.0.0.0"
          - "--port"
          - "5000"
        envFrom:
        - secretRef:
            name: mlflow-db-secret
        ports:
        - containerPort: 5000
```

```bash
kubectl apply -f mlflow-deploy.yaml
```

---

## 🌐 Phase 10: Expose MLflow (LoadBalancer)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mlflow-lb
spec:
  type: LoadBalancer
  selector:
    app: mlflow
  ports:
  - port: 80
    targetPort: 5000
```

```bash
kubectl apply -f svc.yaml
kubectl get svc mlflow-lb
```

Open in browser:

```
http://<EXTERNAL-IP>
```

---

## 🧪 Phase 11: End-to-End Test

```python
import mlflow

mlflow.set_tracking_uri("http://<EXTERNAL-IP>")
mlflow.set_experiment("prod-test")

with mlflow.start_run():
    mlflow.log_param("env", "production")
    mlflow.log_metric("accuracy", 0.99)
```

---







