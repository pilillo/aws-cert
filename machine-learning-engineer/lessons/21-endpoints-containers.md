# Many models, containers and targets

**Why it matters:** a hundred small models on a hundred endpoints is a cost disaster. The exam checks that you know how to share.

<div class="dia"><svg viewBox="0 0 640 170" role="img" aria-label="Three ways to share an endpoint: a multi-model endpoint loads models on demand, a pipeline runs containers in sequence, and inference components give each model its own slice of resources."><rect class="y" x="10" y="8" width="297" height="46"/><text x="22" y="27" class="ty">Multi-model</text><text x="22" y="45" class="ty">one container</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="b" x="333" y="8" width="297" height="46"/><text x="345" y="27">Many models</text><text x="345" y="45" class="m">loaded on demand</text><rect class="y" x="10" y="66" width="136" height="34"/><text x="22" y="88" class="ty">Pipeline</text><line class="ln" x1="146" y1="83" x2="172" y2="83"/><path class="f" d="M164 79L172 83L164 87z"/><rect class="b" x="172" y="66" width="136" height="34"/><text x="184" y="88">Prepare</text><line class="ln" x1="307" y1="83" x2="333" y2="83"/><path class="f" d="M326 79L333 83L326 87z"/><rect class="b" x="333" y="66" width="136" height="34"/><text x="345" y="88">Predict</text><line class="ln" x1="468" y1="83" x2="494" y2="83"/><path class="f" d="M488 79L494 83L488 87z"/><rect class="b" x="494" y="66" width="136" height="34"/><text x="506" y="88">Post-process</text><rect class="y" x="10" y="112" width="189" height="46"/><text x="22" y="131" class="ty">Components</text><line class="ln" x1="199" y1="135" x2="225" y2="135"/><path class="f" d="M218 131L225 135L218 139z"/><rect class="b" x="225" y="112" width="189" height="46"/><text x="237" y="131">Model A</text><text x="237" y="149" class="m">1 GPU</text><rect class="b" x="441" y="112" width="189" height="46"/><text x="453" y="131">Model B</text><text x="453" y="149" class="m">2 GPUs</text></svg></div>

## Sharing an endpoint
| Option | Use when |
|---|---|
| **Multi-model endpoint** | many models with the **same framework**; models load from S3 on demand, so rare ones have a cold start |
| **Multi-container endpoint** | models with **different** frameworks, each called directly |
| **Inference pipeline** | 2 to **15 containers run in sequence**: pre-process → predict → post-process |
| **Inference components** | several models, each with its own CPU, GPU and memory share, scaled separately; the flexible choice for FMs |

An inference pipeline keeps the **same pre-processing** in training and serving, which prevents skew.

## Container rules
A SageMaker hosting container must:
- run a web server on **port 8080**,
- answer **`/ping`** (health check) and **`/invocations`** (predictions),
- respond within 60 seconds,
- find the model files in **`/opt/ml/model`**.

Endpoint creation fails on the health check? Look at the container's logs in **CloudWatch Logs** first: wrong port, slow model loading or a missing library.

## Models trained elsewhere
Package the files as `model.tar.gz`, upload to S3, choose an AWS framework container or bring your own from **Amazon ECR**, then call:

```
create_model → create_endpoint_config → create_endpoint
```

Fine-tuned LLM weights can also go to Bedrock through **Custom Model Import**, with nothing to host.

## Other places to run a model
| Target | Choose when |
|---|---|
| **SageMaker endpoint** | the default: scaling, variants and monitoring built in |
| **AWS Lambda** | small CPU model, rare calls; container images up to **10 GB**, no GPU |
| **Amazon ECS** | you already run containers there |
| **Amazon EKS** | the team standardised on Kubernetes |
| **AWS Batch** | large offline jobs in containers |

## Exam traps
- Same framework, thousands of models → multi-model. Different frameworks → multi-container.
- Scaling before prediction at serving time → inference pipeline, not code in every client app.
- Container works locally but the endpoint fails health checks → port 8080 and `/ping`.

## Recap
- Share endpoints to raise utilisation.
- Port 8080, `/ping`, `/invocations`.
- SageMaker first; Lambda for tiny models; ECS or EKS when the company already lives there.
