# Amazon EKS

**Amazon Elastic Kubernetes Service (EKS)** is a managed Kubernetes service that runs and scales the Kubernetes control plane for you on AWS.

> **Info:** You still connect to and manage your cluster using standard `kubectl` commands.

Route HTTP/HTTPS traffic to pods via an ALB or NLB using the **AWS Load Balancer Controller**.

## Compute Node Options

* **Amazon EKS Auto Mode**: Fully manages Kubernetes cluster infrastructure (compute, storage, and networking) with built-in Karpenter-based dynamic EC2 node provisioning, automatic OS patching, and workload resource optimization—eliminating manual Node Group management.
* **Amazon EC2**:
  * **Managed Node Groups**: AWS provisions and manages EC2 node lifecycle and upgrades.
  * **Self-Managed Node Groups**: You manage EC2 Auto Scaling Groups directly.
  * **Karpenter**: Open-source, cloud-native Kubernetes node autoscaler that provisions right-sized EC2 instances dynamically.
* **AWS Fargate**: Serverless compute for pods without managing nodes.
* **Hybrid / External Nodes**: On-premises servers connected to your EKS cluster.

---

## EKS Add-Ons

**AWS-Managed Add-Ons:**
* **Amazon VPC CNI**: Provides native VPC pod networking.
* **CoreDNS**: Provides cluster DNS and service discovery.
* **kube-proxy**: Maintains network rules for Kubernetes Services.
* **Amazon EKS Pod Identity Agent**: Grants AWS IAM permissions to pods via Kubernetes service accounts.
* **Storage & Observability**: Amazon EBS CSI Driver, Amazon EFS CSI Driver, Mountpoint for Amazon S3 CSI Driver, CSI Snapshot Controller, Amazon GuardDuty Agent, AWS Distro for OpenTelemetry (ADOT), and Amazon CloudWatch Observability Agent.

Third-party and community add-ons: [AWS Marketplace Add-Ons](https://docs.aws.amazon.com/eks/latest/userguide/workloads-add-ons-available-vendors.html) | [Community Add-Ons](https://docs.aws.amazon.com/eks/latest/userguide/community-addons.html)

---

## EKS Connector

Registers any conformant external Kubernetes cluster so you can view its state and workloads directly in the Amazon EKS Console.

```bash
helm -n eks-connector install eks-connector \
  oci://public.ecr.aws/eks-connector/eks-connector-chart \
  --set eks.activationCode="<your-activation-code>" \
  --set eks.activationId="<your-activation-id>" \
  --set eks.agentRegion="<your-region>"
```

---

## `eksctl`

An official CLI tool for creating and managing EKS clusters (EC2 nodes, Fargate profiles, or private clusters on AWS Outposts) using simple commands or declarative YAML configs.

```bash
# Create a cluster with defaults (auto-generated name, 2x m5.large nodes, dedicated VPC)
eksctl create cluster

# Create a cluster from a config file
eksctl create cluster -f cluster.yaml
```

---

## Amazon EKS Distro (EKS-D)

[Amazon EKS Distro (EKS-D)](https://distro.eks.amazonaws.com/) is the open-source Kubernetes distribution used by Amazon EKS, packaged for running consistent, secure Kubernetes clusters anywhere (hybrid, on-premises, or local dev/test).

* **Installation options**: `kubeadm`, `kOps`, **EKS Anywhere**, or third-party tools (Pulumi, Datadog, Sysdig, Kubestack).
* **Bundled components**: Kubernetes, `etcd`, CoreDNS, [CNI plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/), CSI sidecars, `aws-iam-authenticator`, and Kubernetes Metrics Server.

---

## Amazon EKS Anywhere

Deployment option for creating and operating self-managed Kubernetes clusters on-premises using **EKS Distro**, with optional visibility in the AWS Management Console.

* Requires an **Admin Machine** during cluster lifecycle operations (does not need to stay running continuously; stores critical artifacts like `kubeconfig`, SSH keys, and cluster spec YAML).
* **Supported targets**: VMware vSphere, Bare Metal (Tinkerbell), AWS Snowball Edge, Apache CloudStack, Nutanix, and **Docker** (local development).
* **Pricing**: Open-source and free to use; optional 24/7 enterprise support subscription (\$24,000/cluster for 1-year term, or \$18,000/cluster/year for 3-year term).

<figure><img src="../../../../.gitbook/assets/whatis.png" alt=""><figcaption></figcaption></figure>
