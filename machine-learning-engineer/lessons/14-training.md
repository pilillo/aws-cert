# Training on SageMaker AI: jobs, script mode, Spot and distribution

**Why it matters:** "train faster" and "train cheaper" appear again and again, and each has a short list of right answers.

<div class="dia"><svg viewBox="0 0 640 90" role="img" aria-label="A SageMaker training job pulls a container from ECR and data from S3, runs on managed instances, and writes the model back to S3."><rect class="b" x="10" y="8" width="189" height="46"/><text x="22" y="27">S3 data</text><text x="22" y="45" class="m">+ ECR image</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="y" x="225" y="8" width="189" height="46"/><text x="237" y="27" class="ty">Training job</text><text x="237" y="45" class="ty">managed instances</text><line class="ln" x1="415" y1="31" x2="441" y2="31"/><path class="f" d="M434 27L441 31L434 35z"/><rect class="b" x="441" y="8" width="189" height="46"/><rect class="g" x="441" y="8" width="6" height="46"/><text x="453" y="27">model.tar.gz</text><text x="453" y="45" class="m">in S3</text><text x="10" y="80" class="m">Instances start for the job and stop when it ends: you pay only for the run</text></svg></div>

## Three ways to bring your code
| Option | You provide | When |
|---|---|---|
| **Built-in algorithm** | data and hyperparameters | a standard problem |
| **Script mode** | your training script, AWS framework container (PyTorch, TensorFlow, scikit-learn) | most custom work |
| **Your own container** | a Docker image in Amazon ECR | unusual languages or libraries |

If you only need one extra Python package, add a `requirements.txt` or **extend** the AWS image. Don't build a container from zero.

## Cheaper: managed Spot training
Spot capacity can cut training cost by **up to 90%**, but AWS can take it back. Save **checkpoints** to S3 so the job **resumes** from the last one. Good for jobs that can wait; not for a deadline in an hour.

## Faster: distributed training
- **Data parallel**: every GPU has the **whole model** and a different slice of the **data**. Use it when there is a lot of data and the model fits on one GPU.
- **Model parallel**: the **model is split** across GPUs. Use it when the model **doesn't fit** in one GPU's memory.

Keep instances in one Availability Zone with fast networking (**EFA**). With more GPUs the total batch grows, so the learning rate usually needs adjusting.

## Other ways to save time
- **Warm pools** keep instances alive between jobs, so the next experiment starts quickly.
- **Early stopping** ends a run when validation results stop improving.
- **Fast file mode** streams data instead of downloading it first.
- **SageMaker HyperPod**: long-running clusters for training foundation models for weeks; it **detects and replaces faulty hardware** automatically.

## Core hyperparameters
- **Epoch**: one full pass over the data. Too many → overfitting.
- **Batch size**: examples per update. Larger is faster but needs more memory. "Out of memory" → reduce it first.
- **Step**: one update; steps per epoch = examples ÷ batch size.
- **Learning rate**: size of each update. Too high → the loss jumps around or explodes; too low → training crawls.

## Exam traps
- CUDA out of memory → smaller batch, gradient accumulation or mixed precision; model too large → model parallel.
- Spot without checkpoints starts again from zero after an interruption.
- Model fits on one GPU but the data is huge → data parallel.

## Recap
- Script mode is the default for custom code.
- Spot + checkpoints saves up to 90%.
- Split the data when data is big, split the model when the model is big.
