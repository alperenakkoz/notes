# Amazon EKS

**Amazon Elastic Kubernetes Service (EKS)** is a managed Kubernetes service that runs and scales the Kubernetes control plane for you on AWS.

> **Note:** You still connect to and manage your cluster using standard `kubectl` commands. Route HTTP/HTTPS traffic to pods via an ALB or NLB using the **AWS Load Balancer Controller**.

---

## Compute Node Options

EKS supports multiple compute models depending on how much infrastructure control versus automation you want:

| Compute Option | Who Manages Nodes? | Key Characteristics |
| --- | --- | --- |
| **Amazon EKS Auto Mode** | AWS (fully managed compute, storage, and networking) | Built-in Karpenter-based dynamic EC2 node provisioning, automatic OS patching, and workload resource optimization—eliminates manual Node Group management. |
| **Managed Node Groups (EC2)** | AWS manages EC2 node lifecycle & upgrades | Simplifies provisioning and rolling updates of EC2 worker nodes. |
| **Self-Managed Node Groups (EC2)** | You manage EC2 Auto Scaling Groups directly | Full control over AMIs, bootstrap scripts, and scaling configuration. |
| **Karpenter (EC2)** | Open-source Kubernetes node autoscaler | Cloud-native autoscaler that provisions right-sized EC2 instances dynamically based on pending pods. |
| **AWS Fargate** | Serverless (no nodes to manage) | Runs pods on serverless compute without provisioning or patching EC2 instances. |
| **Hybrid / External Nodes** | You manage on-premises hardware | Connects on-premises servers as worker nodes to your AWS EKS cluster. |

---

## EKS Add-Ons

EKS provides AWS-managed add-ons for core cluster networking, identity, storage, security, and observability:

| Category | AWS-Managed Add-Ons |
| --- | --- |
| **Networking & DNS** | **Amazon VPC CNI** (native VPC pod networking), **CoreDNS** (cluster DNS & service discovery), **kube-proxy** (network rules for Kubernetes Services) |
| **Identity** | **Amazon EKS Pod Identity Agent** (grants AWS IAM permissions to pods via Kubernetes service accounts) |
| **Storage** | **Amazon EBS CSI Driver**, **Amazon EFS CSI Driver**, **Mountpoint for Amazon S3 CSI Driver**, **CSI Snapshot Controller** |
| **Security & Observability** | **Amazon GuardDuty Agent**, **AWS Distro for OpenTelemetry (ADOT)**, **Amazon CloudWatch Observability Agent** |

Third-party and community add-ons: [AWS Marketplace Add-Ons](https://docs.aws.amazon.com/eks/latest/userguide/workloads-add-ons-available-vendors.html) | [Community Add-Ons](https://docs.aws.amazon.com/eks/latest/userguide/community-addons.html)

---

## Cluster Management CLI: `eksctl`

`eksctl` is an official CLI tool for creating and managing EKS clusters (EC2 nodes, Fargate profiles, or private clusters on AWS Outposts) using simple commands or declarative YAML configs.

```bash
# Create a cluster with defaults (auto-generated name, 2x m5.large nodes, dedicated VPC)
eksctl create cluster

# Create a cluster from a config file
eksctl create cluster -f cluster.yaml
```

---

## Hybrid & On-Premises EKS Options

AWS offers three distinct tools for running or viewing Kubernetes outside the AWS cloud—each serves a different purpose:

| Tool | What It Is | Primary Use Case |
| --- | --- | --- |
| **EKS Connector** | Read-only registration agent | View any conformant external Kubernetes cluster's state and workloads in the Amazon EKS Console. |
| **Amazon EKS Distro (EKS-D)** | Open-source Kubernetes distribution | Build and run the exact Kubernetes distribution used by EKS anywhere (hybrid, on-premises, local dev/test). |
| **Amazon EKS Anywhere** | Turnkey on-premises cluster deployment tool | Create and operate self-managed on-premises Kubernetes clusters built on **EKS Distro**, with optional AWS Console visibility. |

### EKS Connector

Registers any conformant external Kubernetes cluster so you can view its state and workloads directly in the Amazon EKS Console.

```bash
helm -n eks-connector install eks-connector \
  oci://public.ecr.aws/eks-connector/eks-connector-chart \
  --set eks.activationCode="<your-activation-code>" \
  --set eks.activationId="<your-activation-id>" \
  --set eks.agentRegion="<your-region>"
```

### Amazon EKS Distro (EKS-D)

[Amazon EKS Distro (EKS-D)](https://distro.eks.amazonaws.com/) is the open-source Kubernetes distribution used by Amazon EKS, packaged for running consistent, secure Kubernetes clusters anywhere (hybrid, on-premises, or local dev/test).

* **Installation options**: `kubeadm`, `kOps`, **EKS Anywhere**, or third-party tools (Pulumi, Datadog, Sysdig, Kubestack).
* **Bundled components**: Kubernetes, `etcd`, CoreDNS, [CNI plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/), CSI sidecars, `aws-iam-authenticator`, and Kubernetes Metrics Server.

### Amazon EKS Anywhere

Deployment option for creating and operating self-managed Kubernetes clusters on-premises using **EKS Distro**, with optional visibility in the AWS Management Console.

* **Admin Machine**: Required during cluster lifecycle operations (does not need to stay running continuously; stores critical artifacts like `kubeconfig`, SSH keys, and cluster spec YAML).
* **Supported targets**: VMware vSphere, Bare Metal (Tinkerbell), AWS Snowball Edge, Apache CloudStack, Nutanix, and **Docker** (local development).
* **Pricing**: Open-source and free to use; optional 24/7 enterprise support subscription (\$24,000/cluster for 1-year term, or \$18,000/cluster/year for 3-year term).

<figure><img src="../../../../.gitbook/assets/whatis.png" alt=""><figcaption></figcaption></figure>
