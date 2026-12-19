# CI/CD, safe rollouts and prompt versions

**Why it matters:** most failures come from changes. This lesson covers how a change is built, tested, released in small steps and taken back.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="A canary release: first a small share of traffic goes to the new fleet, alarms are watched during the baking period, then all traffic moves or everything rolls back."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">100% old fleet</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Canary 10%</text><text x="237" y="45" class="ty">watch alarms</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><rect class="g" x="441" y="8" width="6" height="46"/><text x="453" y="27">100% new fleet</text><text x="10" y="80" class="m">Alarm during the baking period: all traffic goes back to the old fleet</text></svg></div>

## The developer tools
| Service | Role |
|---|---|
| **CodePipeline** | runs the stages: source → build → test → approve → deploy |
| **CodeBuild** | builds and tests; commands live in **`buildspec.yml`** |
| **CodeDeploy** | shifts traffic for EC2, ECS and Lambda, with automatic rollback |
| **CodeConnections** | links **GitHub, GitLab, Bitbucket** to the pipeline |
| **CodeCommit** | private Git repositories on AWS |
| **CodeArtifact** | private Python, npm or Maven packages |

## Common errors
| Symptom | Cause |
|---|---|
| "Cannot connect to the Docker daemon" in CodeBuild | **privileged mode** is off |
| Source stage can't read GitHub | connection still **PENDING**: finish it in the console |
| `AccessDenied` on push to ECR or S3 | the CodeBuild **service role** lacks permission |
| Manual approval stops the release | no answer within **seven days** counts as rejected |

## Releasing a model: SageMaker deployment guardrails
- **All at once**: switch everything, watch, then remove the old fleet.
- **Canary**: one small part first, then the rest. **Two steps.**
- **Linear**: equal steps, such as 20% at a time.
- **Rolling**: replaces **5–50%** of the fleet per batch, so it needs **less extra capacity**. Good for scarce GPU instances.

During the **baking period** SageMaker watches your **CloudWatch alarms** and **rolls back automatically** if one fires. **No alarms configured = no automatic rollback.**

## Testing ML and AI changes
1. **Unit tests** for feature code and tools.
2. **Data checks**: schema and quality rules.
3. **Model tests**: score against a threshold and against production.
4. **Integration test** on a staging endpoint.
5. For FMs: **prompt tests** on a golden dataset with automatic metrics or an LLM judge. Accept a range of good answers, not one exact text.

## Managing prompts
**Amazon Bedrock Prompt Management** stores prompts with **variables**, model and settings, and compares up to **three variants** side by side. Save a **version** (a fixed snapshot) and let the application use that version, not the draft. Bedrock **Flows** use versions plus **aliases**: move the alias to release or roll back.

Fine-tuned FMs need versions too: record base model, training data, settings and evaluation results, and change the deployed model ID through the pipeline.

## Exam traps
- Canary = two steps, linear = many equal steps.
- Guardrails without alarms don't roll back.
- A prompt change is a production change: version it, test it, release it.

## Recap
- CodePipeline coordinates, CodeBuild builds, CodeDeploy shifts traffic.
- Canary or linear for safety, rolling for scarce GPUs.
- Version prompts like code.
