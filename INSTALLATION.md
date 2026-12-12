# Installation Guide: NGINX on Amazon EKS

> AWS charges for these resources while they run, so finish with the cleanup step.

## 1. Set up the server

Launch an Ubuntu EC2 instance (`t3.micro`, 8 GB), allow SSH from your IP and connect.

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
sudo apt update && sudo apt upgrade -y
```

Now we have an EC2 server with an 8 GB disk, a public IP and a security group that allows SSH on port 22. It's our workstation, and all commands run here.

## 2. Install AWS CLI

```bash
sudo apt install -y unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

The server now has the `aws` command, so it can talk to AWS.

## 3. Attach an IAM role

In **EC2**, select the server, then **Actions → Security → Modify IAM role**. Choose a role with EKS cluster permissions.

With the role attached, the server can create AWS resources without storing access keys.

## 4. Install kubectl and eksctl

```bash
curl -LO "https://dl.k8s.io/release/v1.37.0/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin/
```

We now have `eksctl` to create the cluster and `kubectl` to manage what runs inside it.

## 5. Create the cluster

```bash
eksctl create cluster --name my-cluster --region eu-north-1 \
  --node-type c7i-flex.large --zones eu-north-1a,eu-north-1b

aws eks update-kubeconfig --region eu-north-1 --name my-cluster
kubectl get nodes
```

In about 15-20 minutes, AWS builds the EKS cluster and two worker node servers, along with a VPC, 2 public and 2 private subnets, route tables, an internet gateway, a NAT gateway, security groups and IAM roles. Both nodes should show `Ready`.

## 6. Deploy NGINX

Create [`deployment.yml`](kubernetes/deployment.yml) on the server, then run:

```bash
kubectl apply -f deployment.yml
kubectl get pods
```

Kubernetes creates a Deployment and a ReplicaSet, which run 2 NGINX pods on the worker nodes. If one stops, a new one takes its place.

## 7. Create the Service

Create [`service.yml`](kubernetes/service.yml) on the server, then run:

```bash
kubectl apply -f service.yml
kubectl get svc
kubectl get endpoints nginx-service
```

This Service gets a Classic Load Balancer from AWS, with a port 80 listener, its own security group and a health check. Both worker nodes are added as target instances, so people on the internet can reach the NGINX pods.

## 8. Open the application

Copy the `EXTERNAL-IP` shown for `nginx-service` and open it with `http://`, not `https://`. You should see **Welcome to nginx!**

## 9. Cleanup

```bash
kubectl delete -f service.yml
kubectl delete -f deployment.yml
eksctl delete cluster --name my-cluster --region eu-north-1
```

This removes the load balancer and cluster. Terminate the server too if you no longer need it.
