# Security services in practice: detect, investigate, harden, prove

**Why it matters:** many secure-domain questions describe a need ("find vulnerable images", "prove to an auditor", "stop credential theft from instances") and ask which service or setting fits. Knowing what each one does, and what it does *not* do, wins those points.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="GuardDuty, Inspector and Macie send findings to Security Hub CSPM, which also runs best-practice checks. An EventBridge rule on findings triggers automatic fixes with Lambda or Systems Manager. Detective is used to investigate the root cause."><rect class="b" x="10" y="20" width="170" height="40"/><text x="22" y="45">GuardDuty: threats</text><rect class="b" x="10" y="74" width="170" height="40"/><text x="22" y="99">Inspector: CVEs</text><rect class="b" x="10" y="128" width="170" height="40"/><text x="22" y="153">Macie: PII in S3</text><line class="ln" x1="180" y1="40" x2="230" y2="80"/><line class="ln" x1="180" y1="94" x2="230" y2="94"/><line class="ln" x1="180" y1="148" x2="230" y2="108"/><rect class="y" x="230" y="56" width="180" height="64"/><text x="244" y="82" class="ty">Security Hub CSPM</text><text x="244" y="104" class="ty">findings + checks</text><line class="ln" x1="410" y1="88" x2="450" y2="88"/><rect class="b" x="450" y="60" width="180" height="56"/><rect class="g" x="450" y="60" width="6" height="56"/><text x="464" y="83">EventBridge rule</text><text x="464" y="104" class="m">Lambda or SSM fixes</text><line class="ln" x1="320" y1="120" x2="320" y2="148"/><rect class="b" x="225" y="148" width="190" height="34"/><text x="237" y="170">Detective: root cause</text></svg></div>

## Detect
- **Amazon GuardDuty** detects threats (compromised instances, crypto-mining, unusual API calls, credential misuse) by analyzing its **foundational data sources: CloudTrail management events, VPC Flow Logs and Route 53 Resolver DNS query logs**. It reads them through an **independent and duplicated stream**: you don't have to turn on flow logs or change trails for GuardDuty to work, and GuardDuty doesn't manage or store them for you.
- **Amazon Inspector** continually scans **EC2 instances, container images in Amazon ECR and Lambda functions** for **software vulnerabilities and unintended network exposure**.
- **Amazon Macie** finds **sensitive data (PII, credentials) in S3**.
- **AWS Config** records configuration and evaluates rules ("every EBS volume encrypted").

## Aggregate, automate, investigate
- **AWS Security Hub CSPM** (Cloud Security Posture Management) collects findings across accounts, AWS services and partner products, and checks your environment against **security standards**: AWS Foundational Security Best Practices, CIS, PCI DSS and NIST. Its checks rely on **AWS Config**.
- **Automate the response**: findings are events, so an **EventBridge rule** can call Lambda or a Systems Manager Automation runbook (isolate an instance, revoke a key, close a port).
- **Amazon Detective** helps **find the root cause** of a finding: it collects log data automatically and builds graphs of activity linked to GuardDuty findings. Detect with GuardDuty → investigate with Detective.

### What each one looks at
| Service | Looks at | Produces | Blocks anything? |
|---|---|---|---|
| GuardDuty | CloudTrail events, VPC Flow Logs, DNS logs | threat findings | no |
| Inspector | EC2, ECR container images, Lambda | vulnerability and exposure findings | no |
| Macie | objects in S3 | sensitive-data findings | no |
| Config | resource configurations | compliance status per rule | no (remediation is optional) |
| Security Hub CSPM | findings from the services above and partners, plus standards checks | one prioritized view across accounts | no |
| Detective | log data linked to a finding | graphs to find the root cause | no |

None of them blocks traffic: that's the job of security groups, NACLs, WAF, Network Firewall and Shield. Use **EventBridge** to turn a finding into an action.

## Prove compliance
- **AWS Artifact**: **on-demand downloads of AWS security and compliance documents** (ISO, PCI, SOC reports), and the place to review and accept **agreements** with AWS (for example a business associate addendum for health data).
- **AWS Audit Manager**: continually collects **evidence** that your controls work, for an audit. It is **no longer open to new customers**; existing customers keep using it.
- **AWS Firewall Manager**: one administrator account applies **WAF, Shield Advanced, security group, network ACL, Network Firewall and Route 53 Resolver DNS Firewall** policies across all accounts, including new ones. It needs **AWS Organizations** and **AWS Config**.

**Artifact vs Audit Manager:** Artifact gives you **AWS's** compliance reports about AWS's own infrastructure; Audit Manager collects evidence about **your** controls in your accounts.

## Harden by default
- **EBS encryption by default** is a **per-Region account setting**: new volumes and snapshot copies are encrypted automatically. It doesn't encrypt **existing** volumes (copy a snapshot with encryption and create a new volume).
- **Encrypt an existing RDS instance**: you can't switch encryption on for a running instance. Create a **new encrypted instance** from it: restore from a snapshot (or a snapshot copy) with a KMS key, create an **encrypted read replica in the same Region and promote it**, or use a **blue/green deployment**, which keeps the copy in sync and minimizes downtime. Older material only describes the snapshot route.
- **IMDSv2**: the instance metadata service (`169.254.169.254`) hands out the instance role's credentials. IMDSv2 uses **session-oriented requests with a token** obtained by a PUT, adding defense in depth against open firewalls, reverse proxies and server-side request forgery (SSRF) vulnerabilities. **Require IMDSv2** on instances and in launch templates.
- **Shell access without SSH keys**: **Session Manager** (no inbound ports, no bastion) or **EC2 Instance Connect** (SSH controlled by **IAM policies**, every connection logged in CloudTrail, no shared keys).
- **CloudTrail log file integrity validation** uses SHA-256 hashing and RSA signing (digest files) so you can prove that log files weren't **modified, deleted or forged** after delivery. Combine it with S3 Object Lock for tamper-proof audit logs.

## Exam traps
- "Detect compromised instances or unusual API calls" → GuardDuty. "Scan container images for CVEs" → Inspector. "PII in S3" → Macie.
- "Single dashboard of findings and compliance scores across accounts" → Security Hub CSPM. "Investigate the root cause" → Detective.
- "Download the provider's SOC 2 or PCI report" → Artifact, not Audit Manager.
- "Apply WAF rules to every new account automatically" → Firewall Manager.
- "Prove CloudTrail logs weren't altered" → log file integrity validation.

## Recap
- GuardDuty (threats), Inspector (vulnerabilities), Macie (sensitive data), Config (configuration) detect; Security Hub CSPM aggregates; Detective investigates; EventBridge automates.
- Artifact gives AWS's compliance reports; Firewall Manager centralizes firewall policy.
- Harden by default: EBS encryption by default, IMDSv2, Session Manager or Instance Connect, CloudTrail integrity validation.
