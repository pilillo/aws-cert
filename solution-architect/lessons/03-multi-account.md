# Many accounts, many users: Organizations, SCPs, Identity Center, Cognito

**Why it matters:** real companies run dozens of AWS accounts. The exam tests how to govern them centrally and how people and app users sign in.

<div class="dia"><svg viewBox="0 0 640 210" role="img" aria-label="An organization: a management account at the top, organizational units below it, member accounts inside each OU. An SCP attached to an OU applies to every account below it, but not to the management account."><rect class="y" x="230" y="10" width="180" height="40"/><text x="244" y="35" class="ty">Management account</text><line class="ln" x1="320" y1="50" x2="160" y2="80"/><line class="ln" x1="320" y1="50" x2="480" y2="80"/><rect class="b" x="80" y="80" width="160" height="40"/><text x="110" y="105">OU: Production</text><rect class="b" x="400" y="80" width="160" height="40"/><text x="440" y="105">OU: Sandbox</text><rect class="b" x="80" y="126" width="190" height="22"/><rect class="r" x="80" y="126" width="6" height="22"/><text x="92" y="142" class="m">SCP: deny outside EU</text><rect class="b" x="40" y="160" width="110" height="36"/><rect class="g" x="40" y="160" width="6" height="36"/><text x="56" y="183">Account A</text><rect class="b" x="170" y="160" width="110" height="36"/><rect class="g" x="170" y="160" width="6" height="36"/><text x="186" y="183">Account B</text><rect class="b" x="425" y="160" width="110" height="36"/><rect class="g" x="425" y="160" width="6" height="36"/><text x="441" y="183">Account C</text></svg></div>

## AWS Organizations
**Organizations** groups accounts under one **management account**, arranged in **organizational units (OUs)**. It gives **consolidated billing** (one bill, combined volume discounts, shared Reserved Instance and Savings Plans benefits) and central policies.

**Service control policies (SCPs)** set the *maximum* permissions for member accounts in an OU — for example "no one may disable CloudTrail" or "only use eu-west-1 and eu-central-1". Key rules:
- SCPs **never grant** permissions; IAM policies still must allow the action.
- SCPs affect **every user and role in member accounts, including their root user**.
- SCPs **don't affect the management account** — one reason to keep workloads out of it.

**Tag policies** standardize the tags used on resources across the organization's accounts (keys, capitalization, allowed values) — useful for cost allocation.

## AWS Control Tower
**Control Tower** sets up a well-architected multi-account **landing zone** for you on top of Organizations: a log-archive account, an audit account, account factory for new accounts, and **controls** (guardrails) of three kinds: **preventive** (for example SCPs), **detective** (for example AWS Config rules) and **proactive** (checks before resources are deployed). "Quickest way to set up and govern a new multi-account environment" → Control Tower.

**Organizations vs Control Tower:** Organizations is the structure itself (accounts, OUs, SCPs, one bill). Control Tower is an automated setup *built on* Organizations that creates the standard accounts and switches on the controls for you.

## Cross-account access with roles
Account B creates a role whose **trust policy** names account A as a principal. A user in A calls `sts:AssumeRole` and works in B with temporary credentials. No duplicate users, and B controls what the role can do. Third parties use an **external ID** in the trust policy to avoid the confused-deputy problem.

## Workforce sign-in: IAM Identity Center and federation
**IAM Identity Center** (AWS Single Sign-On was renamed IAM Identity Center in 2022) is the recommended way to give employees access to many accounts: one portal, **permission sets** that become roles in each account, and identities from its own directory, from **Microsoft Active Directory** (via AWS Directory Service) or from an external **SAML 2.0** identity provider such as Okta or Entra ID.

Federation means users keep their corporate identity; AWS trusts the identity provider and gives them a role. Use it whenever the question says "users already exist in the corporate directory" — not one IAM user per employee.

**AWS Directory Service** options: **AWS Managed Microsoft AD** (a real AD in AWS, can trust your on-premises AD) and **AD Connector** (a proxy that sends auth requests to your on-premises AD, stores nothing in AWS).

## Customer sign-in: Amazon Cognito
For users of **your application** (customers, mobile users), use **Amazon Cognito**:
- **User pools**: a user directory — sign-up, sign-in, MFA, social and SAML login — that issues JWT tokens. API Gateway and ALB can check these tokens.
- **Identity pools**: exchange a login (from a user pool, Google, etc., or a guest) for **temporary AWS credentials** so the app can call S3 or DynamoDB directly.

### Who signs in where
| Who signs in | To what | Use |
|---|---|---|
| Employees | AWS accounts (console, CLI) | **IAM Identity Center**, with its own directory, AD or a SAML identity provider |
| Customers of your app | your application | **Cognito user pools** |
| Your app's users, to call AWS directly | S3, DynamoDB from a mobile or web app | **Cognito identity pools** (temporary AWS credentials) |
| Apps that need a real Active Directory in AWS | domain join, Kerberos, trusts | **AWS Managed Microsoft AD** |
| Keep using the on-premises AD only | sign-in checked against it | **AD Connector** (stores nothing in AWS) |

## Exam traps
- SCPs restrict, never grant, and don't apply to the management account.
- Employees → IAM Identity Center/federation. App customers → Cognito.
- "Need AWS credentials in a mobile app" → Cognito identity pool, not keys embedded in the app.
- AD Connector keeps directory data on-premises; Managed Microsoft AD runs AD in AWS.

## Recap
- Organizations + SCPs set guardrails; Control Tower automates the landing zone.
- Cross-account access = role with a trust policy + STS AssumeRole.
- Workforce: Identity Center + IdP. Customers: Cognito user pools (sign-in) and identity pools (AWS credentials).
