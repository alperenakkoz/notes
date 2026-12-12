# EKS Cloud

Amazon EKS is a managed service that eliminates the need to install, operate and maintain your own k8s control plane on AWS.

> **Info:** You are still connecting and managing your cluster via KubeCTL

Use ALB to route traffic to your nodes **via the AWS ALB ingress controller**.

EKS can use for its compıte nodes;

* EC2 instances
  * Managed Node groups : Auto scaling is fully managed by AWS
  * Self managed node groups: Customer can self manage scaling using EC2 ASG
  * Karpenter : cloud native open source autoscaler
* Fargate instances
* External instances (on-premise)

***

#### EKS Add-Ons

**AWS managed Add ons:**

* **Amazon VPC CNI plugin for Kubernetes**
  * Enable pod networking within your cluster.
* **CoreDNS**
  * Enable service discovery within your cluster.
* **Kube-proxy**
  * Enable service networking within your cluster.
* **Amazon EKS Pod Identity Agent**
  * Install EKS Pod Identity Agent to use EKS Pod Identity to grant AWS IAM permissions to pods through Kubernetes service accounts.
* Amazon GuardDuty agent
* Amazon EBS CSI Driver
* Amazon EFS CSI Driver
* Mountpoint for Amazon S3 CSI Driver
* CSI snapshot controller
* AWS Distro for OpenTelemetry
* Amazon CloudWatch Observability agent

Third party add ons:

[https://docs.aws.amazon.com/eks/latest/userguide/workloads-add-ons-available-vendors.html](https://docs.aws.amazon.com/eks/latest/userguide/workloads-add-ons-available-vendors.html)

[https://docs.aws.amazon.com/eks/latest/userguide/community-addons.html](https://docs.aws.amazon.com/eks/latest/userguide/community-addons.html)

***

#### EKS Connector

To register and connect any conformant k8s cluster to AWS and visualize it in the Amazon EKS console.(Bring your own k8s cluster to EKS)

```bash
helm -n eks-connector install eks-connector \
    oci://public.ecr.aws/eks-connector/eks-connector-chart \
    --set eks.activationCode="<your-activation-code>" \
    --set eks.activationId="<your-activation-id>" \
    --set eks.agentRegion="<your-region>"
```

***

#### EKS CTL

is a CLI tool for easily setting up K8s clusters on AWS.

EKS can deploy:

* EC2 backed nodes
* Fargate backed nodes
* To a private cluster on AWS Outposts

```bash
##auto generates name
##two m5.large worker nodes
##EC2 instances configured with AWS EKS AMI
##Deployed in us-west-2 region
##a dedicated VPC
eksctl create cluster

##or use configuration file
eksctl create cluster -f cluster.yaml
```

***

#### EKS Distro

EKS-D is a k8s distribution based on and used by EKS to create reliable and secure k8s clusters.

[https://distro.eks.amazonaws.com/](https://distro.eks.amazonaws.com/)

Use cases:

* Hybrid deployments : consistency between AWS and on-prem
* Development and Testing : Identical prod and dev environment
* AWS Services Extension : AWS integration to on premises setups

Installing methods:

* Community: kubeadm, kinit, kops
* Thirt party : Pulumi, DataDog, SysDig, Kubestack
* **EKS anywhere**

EKS-D comes with the following components:

* [CNI (Container Network Interface) plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
* CoreDNS
* etcd
* CSI Sidecars
* aws-iam-authenticator
* k8s metrics server
* k8s

***

#### EKS Anywhere

Similar to ECS anywhere. Uses EKS Distro as the k8s distribution. You can manage from AWS Management console.

**Admin Machine** is required to run cluster lifecycle operation

* Does not have continuouslyto run
* Critical cluster artifacts are saved to the admin machine on creation. eg. kubeconfig file, ssh keys, the full cluster spec yaml

Cluster can be deployed to:

* VMWare vSphere
* Bare metal (using tinkerbell)
* AWS Snowball Edge
* Apache CloudStack
* Nutanix
* **Docker**(development clusters)

EKS anywhere open source and free! But you can subscribe for enterprise 24/7 support.

* 1 year 24k $ per cluster
* 3 year $ 18k per cluster per year

***

<figure><img src="../../../../.gitbook/assets/whatis.png" alt=""><figcaption></figcaption></figure>
