# Monitoring and audit: CloudWatch, CloudTrail, Config and EventBridge

**Why it matters:** the exam expects you to pick the right tool to *see* a workload (metrics, logs), *audit* who did what, and *check* configurations — and to react automatically.

<div class="dia"><svg viewBox="0 0 640 190" role="img" aria-label="Three questions and three services: How is it performing? CloudWatch. Who did what? CloudTrail. How is it configured and is it compliant? AWS Config. EventBridge reacts to events from all of them."><rect class="b" x="10" y="20" width="200" height="70"/><rect class="g" x="10" y="20" width="6" height="70"/><text x="26" y="46">CloudWatch</text><text x="26" y="72" class="m">how is it performing?</text><rect class="b" x="220" y="20" width="200" height="70"/><rect class="g" x="220" y="20" width="6" height="70"/><text x="236" y="46">CloudTrail</text><text x="236" y="72" class="m">who called which API?</text><rect class="b" x="430" y="20" width="200" height="70"/><rect class="g" x="430" y="20" width="6" height="70"/><text x="446" y="46">AWS Config</text><text x="446" y="72" class="m">how is it configured?</text><rect class="y" x="160" y="130" width="320" height="40"/><text x="176" y="155" class="ty">EventBridge: react automatically</text><line class="ln" x1="110" y1="90" x2="240" y2="130"/><line class="ln" x1="320" y1="90" x2="320" y2="130"/><line class="ln" x1="530" y1="90" x2="400" y2="130"/></svg></div>

## Amazon CloudWatch: metrics, logs and alarms
- **Metrics**: services publish metrics automatically. EC2 basic monitoring sends data points every **5 minutes**; **detailed monitoring** sends them every **1 minute**. Metrics from inside the operating system (for example memory or disk space used) are collected by the **CloudWatch agent**, which also ships log files.
- **Logs**: log groups receive logs from Lambda, ECS, API Gateway, VPC Flow Logs, the agent and more. By default log data is kept **indefinitely**; set a retention period per log group to control cost. **Logs Insights** queries log data interactively. **Subscription filters** stream log events in real time to Kinesis Data Streams, Data Firehose or Lambda (for example to centralize logs from many accounts).
- **Metric filters** turn patterns in log data (for example the count of "ERROR" lines) into CloudWatch metrics — which you can then alarm on.
- **Metric streams** push metrics continuously, with near-real-time delivery, to destinations such as Firehose (and on to S3 or third-party tools).
- **Alarms** watch a metric and act: notify an SNS topic, run an Auto Scaling policy, or perform an EC2 action (stop, terminate, reboot, recover). A **composite alarm** combines several alarms with AND/OR logic to cut alarm noise.
- **EC2 automatic recovery**: when underlying hardware or software fails, an instance can be restored automatically (simplified automatic recovery, or a CloudWatch alarm action).
- **Container Insights** (ECS/EKS), **Lambda Insights** and **Contributor Insights** (top-N contributors, e.g. the IPs generating the most traffic) add ready-made views.

## AWS CloudTrail: who did what
CloudTrail records API calls made through the console, CLI, SDKs and AWS services.
- The **event history** keeps the past **90 days of management events** per Region, viewable and searchable at no extra setup.
- For longer retention, or for **data events** (such as S3 object reads/writes or Lambda invocations), create a **trail** that delivers logs to S3 (and optionally CloudWatch Logs). An organization trail covers every account.
- **CloudTrail Insights** detects **unusual activity** in API call rates and error rates.
"Who deleted this resource?" → CloudTrail.

## AWS Config: configuration and compliance
Config records the **configuration history** of resources and evaluates them with **Config rules** (managed or custom), run when a configuration changes or periodically. Examples: "every EBS volume is encrypted", "no security group allows 0.0.0.0/0 on port 22". Config doesn't block actions — it detects them. **Remediation** fixes noncompliant resources using **Systems Manager Automation documents**, manually or automatically.

### CloudWatch vs CloudTrail vs Config
| | CloudWatch | CloudTrail | Config |
|---|---|---|---|
| Records | how resources **behave**: metrics and logs | **actions**: every API call, who made it, when, from where | how resources are **configured**, version after version |
| Answers | "Is it healthy? Is it slow?" | "Who deleted or changed it?" | "What did its settings look like on Tuesday? Is it compliant?" |
| Can act | alarms trigger SNS, Auto Scaling, EC2 actions | no (EventBridge can react to its events) | remediation with Systems Manager Automation |

Example: someone opens port 22 to the world. **CloudTrail** shows *who* called the API, **Config** shows the security group's rules *before and after* and flags it noncompliant, and a **CloudWatch** alarm would only see it if you turned it into a metric.

## Amazon EventBridge: reacting
EventBridge **rules** match events by pattern or run on a schedule. Typical automations: an EC2 state change → Lambda; a CloudTrail-recorded API call (for example someone creating an IAM access key) → SNS alert; a GuardDuty finding → Step Functions. The **schema registry** stores the structure of events so developers can generate code bindings.

## Which tool?
| Question | Service |
|---|---|
| CPU high, latency rising, alarm me | CloudWatch metrics and alarms |
| Search application logs | CloudWatch Logs (Logs Insights) |
| Who changed the security group yesterday? | CloudTrail |
| Was this bucket public last week; is every volume encrypted? | AWS Config |
| Do something automatically when X happens | EventBridge rule |

## Exam traps
- Memory utilization isn't a default EC2 metric → install the CloudWatch agent.
- CloudTrail event history covers 90 days of management events; keep more (or data events) with a trail to S3.
- Config detects and can remediate; to *prevent* an action use SCPs or IAM.
- Fewer false alarms from several related alarms → composite alarm.

## Recap
- CloudWatch = metrics, logs, alarms; agent for in-guest metrics; logs kept indefinitely by default.
- CloudTrail = API audit (90-day event history; trails for more); Insights for unusual activity.
- Config = configuration history and rules with SSM remediation; EventBridge = automatic reactions.
