**Executive Summary**
This repository documents my implementation of the #TWSThreeTierAppChallenge. Rather than a simple deployment, I focused on "DevOpsifying" the infrastructure lifecycle of a Three-Tier Web Application (ReactJS, NodeJS, MongoDB).

Using a Bastion Host (EC2) as my centralized management plane, I orchestrated the provisioning of a high-availability Amazon EKS (v1.31) cluster, implemented secure IAM-to-RBAC mappings, and established logical isolation through Kubernetes namespaces.

**🛠️ The DevOps Management Plane**
I established a dedicated Ubuntu Bastion Server to act as the single point of truth for cluster orchestration. This centralized management approach ensures that all infrastructure changes are handled in a secure, consistent environment.

Core Tooling Orchestrated:
eksctl: Used for Infrastructure-as-Code (IaC) cluster provisioning.

kubectl: Configured with multi-context profiles for cluster management.

AWS CLI v2: Leveraged for IAM identity management and EKS access entries.

Docker: Utilized for local container verification and image management.

**🏗️ Infrastructure Architecture**
The deployment follows a production-grade networking and security model:

Compute: Amazon EKS Managed Node Groups with t3.medium instances.

Networking: Multi-AZ deployment (us-west-2a, 2c, 2d) ensuring high availability.

Security: Hardened cluster access via EKS Access Entries, mapping IAM Principals to the system:masters Kubernetes group.

Isolation: Logical separation of concerns using dedicated namespaces: frontend, backend, and database.

👨‍💻 My Implementation Journey
1. Management Host Configuration
I initialized the Bastion server with the necessary binary stack to communicate with AWS APIs and the Kubernetes Control Plane.

Bash

# Verification of the orchestrated toolset
aws --version
kubectl version --client
eksctl version
2. EKS Cluster Provisioning
The cluster was defined and deployed using a declarative approach. I focused on EKS version 1.31 to utilize the latest AWS cloud-native features.

Bash

# Provisioning the HA Cluster
eksctl create cluster --name three-tier-cluster --region us-west-2 --node-type t3.medium --nodes 2
3. Solving the Identity Gap (IAM & RBAC)
A key highlight of my work was resolving the "Forbidden" access errors common in EKS. I manually established the identity link between the AWS Root/IAM user and the Kubernetes API.

Challenge: Default IAM users lack permissions in the K8s API.

Solution: Configured EKS Access Entries with AmazonEKSClusterAdminPolicy to bridge the gap between AWS Cloud and K8s Orchestration.

4. Namespace Strategy
I implemented a multi-namespace strategy to ensure zero-overlap between application layers:

Bash

kubectl create namespace frontend
kubectl create namespace backend
kubectl create namespace database