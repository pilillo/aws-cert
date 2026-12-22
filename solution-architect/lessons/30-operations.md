# Operating at scale: Systems Manager, CloudFormation, Beanstalk and advisors

**Why it matters:** "least operational overhead" answers often rely on managed operations tools — patching without logging in, reaching private instances without a bastion, and rebuilding environments from templates.

## AWS Systems Manager (SSM)
A set of tools to operate EC2 instances and on-premises servers (**managed nodes**, running the SSM Agent with an IAM role):
- **Session Manager**: a browser or CLI shell on an instance **without opening inbound ports, maintaining bastion hosts or managing SSH keys**; sessions can be logged to S3 or CloudWatch Logs. The modern replacement for a bastion host.
- **Run Command**: run scripts or commands remotely and securely on many nodes at once.
- **Patch Manager**: automates patching with security and other updates, on a schedule using **maintenance windows**, with compliance reporting.
- **Automation**: runbooks for common tasks (restart, create an AMI) — also used by AWS Config remediation.
- **Parameter Store**: configuration values and secrets (see the encryption lesson).

### Bastion hosts
A **bastion host** is an instance in a public subnet that admins SSH into in order to reach instances in private subnets. Its security group should allow SSH only from the company's IP range. It must be patched and monitored, which is why Session Manager is usually the better answer today.

## Infrastructure as code: AWS CloudFormation
**CloudFormation** creates and updates whole stacks of resources from a **template** (YAML/JSON). Benefits: repeatable environments in any Region or account (**StackSets** deploy across many), changes reviewed like code, easy teardown, and a basis for **immutable infrastructure** and DR (re-create the stack in another Region).

## AWS Elastic Beanstalk
Beanstalk deploys an application and manages the capacity, load balancing, scaling and health monitoring for you, while you keep access to the underlying resources.
- **Web server environment**: serves HTTP behind a load balancer.
- **Worker environment**: processes **long-running or background tasks** (image processing, sending email, generating reports) from an **SQS queue**, so the web tier stays responsive.

## Advisors and reviews
- **AWS Trusted Advisor** inspects your environment and recommends ways to **save money, improve availability and performance, and close security gaps**.
- **AWS Well-Architected Tool** reviews a workload against the Well-Architected Framework and tracks improvements.
- **AWS Health Dashboard** shows AWS events that affect your resources.

| | Trusted Advisor | Well-Architected Tool | Health Dashboard |
|---|---|---|---|
| Looks at | your account's resources, automatically | one workload, through questions you answer | AWS's side: events and maintenance |
| You get | recommendations: cost, security, performance, availability | a review against the framework and an improvement plan | events that affect your resources |

**CloudFormation vs Beanstalk:** with CloudFormation you describe *any* set of resources in a template; with Beanstalk you hand over application code and it builds a standard web or worker environment for you.

## Exam traps
- Shell access to private instances with no inbound ports or keys → Session Manager, not a bastion.
- Patch hundreds of instances on a schedule → Patch Manager with maintenance windows.
- Slow user requests because of heavy background jobs → Beanstalk worker tier (or SQS + workers).
- Recreate an identical environment in another Region quickly → CloudFormation template (StackSets for many accounts/Regions).

## Recap
- SSM: Session Manager (no SSH/bastion), Run Command, Patch Manager, Automation, Parameter Store.
- CloudFormation = infrastructure as code; Beanstalk = managed app platform with web and worker tiers.
- Trusted Advisor and the Well-Architected Tool point out cost, reliability, performance and security improvements.
