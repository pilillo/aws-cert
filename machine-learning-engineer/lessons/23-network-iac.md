# VPC, infrastructure as code and deployment SDKs

**Why it matters:** production endpoints live in private networks and are created by templates, not by clicking in a console.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="A SageMaker model inside private subnets reaches S3 through a gateway endpoint and a database in the same VPC, without internet access."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">Client app</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Endpoint</text><text x="237" y="45" class="ty">private subnets</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">S3</text><text x="453" y="45" class="m">gateway endpoint</text><rect class="y" x="10" y="66" width="297" height="46"/><text x="22" y="85" class="ty">Endpoint</text><text x="22" y="103" class="ty">security group</text><line class="ln" x1="307" y1="89" x2="333" y2="89"/><path class="f" d="M326 85L333 89L326 93z"/><rect class="b" x="333" y="66" width="297" height="46"/><text x="345" y="85">RDS database</text><text x="345" y="103" class="m">same VPC</text></svg></div>

## Endpoints in your VPC
Add a `VpcConfig` with **subnets and security groups** to the model. SageMaker creates network interfaces there, so the container can reach private databases. Use **at least two subnets in different Availability Zones**, even for one instance.

These containers have **no internet access** through the VPC by default. Give them private paths:
- **Gateway endpoint** for **S3** (no additional charge),
- **Interface endpoints** (AWS PrivateLink) for ECR, CloudWatch Logs, STS, the SageMaker runtime or Bedrock.

Job can't download data after you add a VPC? A missing S3 endpoint or route is the first suspect.

## Infrastructure as code
- **AWS CloudFormation**: YAML or JSON templates, deployed as a **stack**.
- **AWS CDK**: the same in Python, TypeScript and others; it generates CloudFormation.

| Need | Feature |
|---|---|
| Use one stack's output (VPC ID) in another | **exports** and `Fn::ImportValue` |
| Reuse a common part | **nested stacks** |
| Preview an update | **change sets** |
| Find manual changes | **drift detection** |
| Offer approved templates to teams | **AWS Service Catalog** |

An exported value can't be changed or deleted while another stack imports it. Replace hard-coded IDs with parameters, so the same template creates dev, test and production.

## Deploying from code
```
import boto3
sm = boto3.client("sagemaker")
sm.create_endpoint(EndpointName="churn",
                   EndpointConfigName="churn-v2")
```
- **`sagemaker`** client: create and update resources.
- **`sagemaker-runtime`** client: `invoke_endpoint`.
- The **SageMaker Python SDK** wraps both with fewer lines.

To change a live endpoint, create a **new endpoint configuration** and call `update_endpoint`. SageMaker keeps the old one serving until the new one is healthy.

## Exam traps
- Calls to `invoke_endpoint` go to the **runtime** client, not the management one.
- Use exports for values shared between stacks, not copy and paste.
- S3 from a private subnet → gateway endpoint is cheaper than a NAT gateway.

## Recap
- VpcConfig = subnets in two zones + security groups.
- Private paths: gateway endpoint for S3, interface endpoints for other services.
- Templates with exports, change sets and drift detection.
