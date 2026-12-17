# IAM: users, groups, roles and how policies are evaluated

**Why it matters:** IAM is the front door of every AWS account. Questions ask who can do what, and why a request is denied.

<div class="dia"><svg viewBox="0 0 640 200" role="img" aria-label="Policy evaluation flow: if any policy has an explicit deny the request is denied; otherwise if some policy allows it, it is allowed; otherwise it is implicitly denied."><rect class="b" x="10" y="80" width="120" height="44"/><text x="26" y="107">Request</text><line class="ln" x1="130" y1="102" x2="170" y2="102"/><rect class="b" x="170" y="20" width="200" height="44"/><rect class="r" x="170" y="20" width="6" height="44"/><text x="182" y="47">Explicit Deny? → DENY</text><rect class="b" x="170" y="80" width="200" height="44"/><rect class="g" x="170" y="80" width="6" height="44"/><text x="182" y="107">An Allow? → ALLOW</text><rect class="b" x="170" y="140" width="200" height="44"/><text x="182" y="167">Neither → implicit deny</text><text x="390" y="47" class="m">deny always wins</text><text x="390" y="107" class="m">checked only if no deny</text><text x="390" y="167" class="m">the default for everything</text></svg></div>

## The building blocks
- **IAM user**: a long-term identity with a password and/or access keys. Use as few as possible.
- **IAM group**: a set of users that share policies. Groups can't contain groups, and a group is not something you can "log in as".
- **IAM role**: an identity with permissions but **no long-term credentials**. Whoever *assumes* it (an EC2 instance, a Lambda function, a user from another account, a federated user) gets **temporary credentials** from **AWS STS**.
- **Policy**: a JSON document listing `Effect` (Allow/Deny), `Action`, `Resource` and optional `Condition`.

```json
{"Effect": "Allow",
 "Action": ["s3:GetObject"],
 "Resource": "arn:aws:s3:::reports/*",
 "Condition": {"Bool": {"aws:MultiFactorAuthPresent": "true"}}}
```

## Identity-based vs resource-based policies
- **Identity-based** policies attach to a user, group or role: "what can this identity do?"
- **Resource-based** policies attach to a resource (S3 bucket policy, SQS queue policy, KMS key policy, Lambda resource policy): "who can use this resource?" They have a `Principal` element, which is how you grant **another account** access without creating users there.

## How a request is evaluated
1. Everything starts **implicitly denied**.
2. If any applicable policy has an **explicit Deny**, the answer is Deny. Nothing overrides it.
3. Otherwise, if an identity-based or resource-based policy **allows** it, it is allowed — as long as guardrails (SCPs, permissions boundaries, session policies) also allow it.

A **permissions boundary** sets the *maximum* permissions an identity-based policy can grant to a user or role. It never grants anything by itself — useful to let developers create roles without letting them escalate privileges.

## Roles for applications
Never put access keys in code or on an instance. Instead:
- EC2 → **instance profile** (a role attached to the instance).
- Lambda → **execution role**.
- ECS task → **task role**.
The SDK picks up the temporary credentials automatically and they rotate on their own.

## Attribute-based access control (ABAC)
Instead of one policy per team or project, **ABAC** grants permissions based on **tags** (AWS calls the attributes tags) on principals and resources. One policy can say "allow when the principal's `project` tag matches the resource's `project` tag" using the condition keys `aws:PrincipalTag` and `aws:ResourceTag`. New projects and people need **new tags, not new policies**, which is why ABAC suits fast-growing environments where role-based policy management has become complex.

## Best practices the exam rewards
- **Least privilege**: grant only the actions and resources needed.
- **MFA** for root and for privileged humans.
- An **account password policy** sets length, complexity, expiry and reuse rules for IAM users' passwords.
- Prefer **roles and temporary credentials** over IAM users with access keys.
- Use **IAM Access Analyzer** to find resources shared outside your account and to generate least-privilege policies.

## Exam traps
- An explicit Deny in any policy beats any number of Allows.
- A permissions boundary or SCP only *limits*; without an Allow in an identity or resource policy, nothing is allowed.
- Groups are for users only; you can't add a role to a group.
- "Hundreds of projects, permissions must follow project membership without new policies" → ABAC with matching tags.
- "Application on EC2 needs to read S3" → role/instance profile, never keys in a config file.

## Recap
- Users and groups for people, roles for everything else (and for people via federation).
- Evaluation: explicit deny → allow → implicit deny.
- Resource-based policies (with `Principal`) are how you share resources across accounts.
