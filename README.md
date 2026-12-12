# NGINX Deployment on Amazon EKS

![AWS](https://img.shields.io/badge/AWS-EKS-FF9900) ![Kubernetes](https://img.shields.io/badge/Kubernetes-1.37-326CE5) ![NGINX](https://img.shields.io/badge/NGINX-web%20server-009639) ![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420)

Provisioned an Amazon EKS cluster with `eksctl`, deployed NGINX with two replicas, and published it to the internet through an AWS Load Balancer.

## Architecture

![Architecture](architecture.png)

## Tech Stack

| Area | Details |
| --- | --- |
| Cloud | AWS, eu-north-1 (Stockholm) |
| Orchestration | Amazon EKS, Kubernetes 1.37 |
| Management server | Ubuntu on EC2 (t3.micro, 8 GB) |
| Worker nodes | 2 x c7i-flex.large across two Availability Zones |
| Tools | AWS CLI, eksctl, kubectl |
| Application | NGINX, 2 replicas |

## Highlights

- Cluster and networking provisioned from a single `eksctl` command
- IAM role on the management server, so no access keys are stored on it
- Worker nodes spread across `eu-north-1a` and `eu-north-1b`
- Declarative Kubernetes manifests for the Deployment and Service
- Load balancer created automatically by a `LoadBalancer` Service

## Workflow

1. Launch and prepare the Ubuntu management server
2. Install the AWS CLI and attach an IAM role
3. Install kubectl and eksctl
4. Create the EKS cluster and verify the nodes
5. Deploy NGINX and expose it with a Service
6. Verify access through the load balancer
7. Clean up the resources

Step-by-step commands: [INSTALLATION.md](INSTALLATION.md)

## Output

### Application live through the load balancer
![NGINX welcome page](screenshots/nginx-page.png)

### EKS cluster
![EKS cluster](screenshots/eks-cluster.png)

### EC2 instances
![EC2 instances](screenshots/ec2-instances.png)

### Load balancer
![Load balancer](screenshots/load-balancer.png)

### Healthy targets
![Target instances](screenshots/target-instances.png)

### Networking provisioned by eksctl
![VPC list](screenshots/vpc-list.png)
![VPC resource map](screenshots/vpc-resource-map.png)
![Subnets](screenshots/subnets.png)
![Route tables](screenshots/route-tables.png)
![Internet gateway](screenshots/internet-gateway.png)

## Key Learnings

- How EKS separates the AWS-managed control plane from worker nodes
- How a Kubernetes Service maps to an AWS load balancer
- Why the application answers on `http://` only: no TLS certificate is configured
- The importance of deleting cloud resources to control cost

## Future Enhancements

- HTTPS with AWS Certificate Manager
- Ingress with an Application Load Balancer
- CI/CD pipeline for automated deployment
- Monitoring with Prometheus and Grafana

## Author

**Anjali T** | Aspiring DevOps Engineer
