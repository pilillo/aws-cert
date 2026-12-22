# Containers on AWS: ECS, EKS, Fargate and ECR

**Why it matters:** the outline asks when to use containers, how to migrate applications into them, and how they are orchestrated.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Two orchestrators, ECS and EKS, each able to run containers on two kinds of capacity: EC2 instances you manage, or Fargate where AWS manages the servers. Images come from ECR."><rect class="y" x="20" y="20" width="160" height="44"/><text x="36" y="47" class="ty">ECR (images)</text><rect class="b" x="230" y="20" width="160" height="44"/><text x="270" y="47">Amazon ECS</text><rect class="b" x="430" y="20" width="160" height="44"/><text x="470" y="47">Amazon EKS</text><line class="ln" x1="180" y1="42" x2="230" y2="42"/><rect class="b" x="230" y="110" width="170" height="70"/><rect class="g" x="230" y="110" width="6" height="70"/><text x="246" y="136">EC2 capacity</text><text x="246" y="158" class="m">you manage instances</text><rect class="b" x="420" y="110" width="170" height="70"/><rect class="g" x="420" y="110" width="6" height="70"/><text x="436" y="136">AWS Fargate</text><text x="436" y="158" class="m">serverless capacity</text><line class="ln" x1="310" y1="64" x2="310" y2="110"/><line class="ln" x1="510" y1="64" x2="510" y2="110"/><line class="ln" x1="310" y1="64" x2="505" y2="110"/><line class="ln" x1="510" y1="64" x2="320" y2="110"/></svg></div>

## Why containers
A **container image** packages an application with its libraries, so it runs the same on a laptop and in production. Containers start in seconds and pack densely on hosts. They suit **microservices**, lifting existing apps without rewriting them, and long-running or custom-runtime workloads that don't fit Lambda.

## The pieces
- **Amazon ECR**: private registry for container images, with image scanning and replication.
- **Amazon ECS**: AWS's own orchestrator. Simple, deeply integrated (IAM task roles, ALB, CloudWatch). A **task definition** describes containers; a **service** keeps N tasks running and registers them with a load balancer.
- **Amazon EKS**: managed **Kubernetes** control plane. Choose it when the company **already uses Kubernetes**, wants portability across clouds/on-premises, or uses Kubernetes tooling.
- **Running outside AWS Regions**:
  - **ECS Anywhere** registers **external instances** (on-premises servers or VMs) in an ECS cluster.
  - EKS reaches your data center with **EKS Hybrid Nodes** (your own servers as nodes) or **AWS Outposts**.
  - **EKS Anywhere** runs self-contained clusters on your infrastructure, including **air-gapped** environments.
  - **EKS Distro (EKS-D)** is the Kubernetes distribution **used by Amazon EKS**, with the same versions and dependencies, for teams building their own clusters.

### Which orchestrator, and where it runs
| | Amazon ECS | Amazon EKS |
|---|---|---|
| What it is | AWS's own container orchestrator | managed **Kubernetes** (open-source standard) |
| What your team must know | ECS concepts: task definitions, services | Kubernetes: pods, deployments, kubectl, Helm |
| Portability | AWS-specific | same tooling on other clouds and on-premises |
| Pick it when | simplest AWS-native option | the company already runs Kubernetes or needs portability |

| Option | Where the containers run | Where the control plane runs |
|---|---|---|
| ECS Anywhere | your own servers or VMs | ECS in an AWS Region |
| EKS Hybrid Nodes | your own servers | EKS in an AWS Region |
| EKS on Outposts | AWS racks in your data center | depends on the Outposts setup |
| EKS Anywhere | your infrastructure, can be air-gapped | your infrastructure too: nothing depends on AWS |
| EKS Distro | wherever you build it | you build and run everything; it's only the Kubernetes distribution |

## Where containers run: EC2 vs Fargate
- **EC2 launch type / node groups**: you manage the instances (patching, scaling, sizing); good for GPU needs, special instance types, or steady high utilization where Reserved Instances or Savings Plans bring costs down.
- **AWS Fargate**: serverless compute for containers. You specify CPU and memory per task; AWS runs and patches the hosts. Choose it for "no servers to manage" container workloads. Fargate Spot gives discounts for interruption-tolerant tasks.

| | EC2 capacity | Fargate |
|---|---|---|
| Who manages the servers | you: patching, scaling, picking instance types | AWS: there are no servers to see |
| You pay for | the instances, used or not | the CPU and memory each task requests |
| Special hardware (GPUs, specific types) | yes | no |
| Cost levers | Reserved Instances, Savings Plans, Spot, packing tasks densely | Savings Plans, Fargate Spot |
| Pick it when | steady high utilization, special hardware, full control | "least operational overhead" |

## Security and scaling
- Give each **task** an **IAM task role** for AWS access — never share the instance's role across unrelated tasks.
- Store secrets in Secrets Manager or Parameter Store and inject them into the task definition.
- **Service Auto Scaling** changes the number of tasks (target tracking on CPU, memory or ALB requests per target). On EC2 capacity, **capacity providers** scale the underlying instances too.

## Migrating applications into containers
Containerize a stateless web tier first; move state out of the container (sessions to ElastiCache or DynamoDB, files to EFS or S3, data to RDS). Existing Kubernetes manifests → EKS. A Docker Compose app with no Kubernetes expertise → ECS on Fargate.

## Exam traps
- "Containers with the least operational overhead" → ECS (or EKS) **on Fargate**.
- "Already standardized on Kubernetes" → EKS, not ECS.
- Shared persistent storage for containers across AZs → **EFS** (EBS volumes are single-AZ).
- Per-container AWS permissions → task role, not instance profile.

## Recap
- ECR stores images; ECS (AWS-native) or EKS (Kubernetes) orchestrates them.
- Fargate removes server management; EC2 capacity gives control and cost levers.
- Keep containers stateless: state goes to EFS, S3, databases or caches.
