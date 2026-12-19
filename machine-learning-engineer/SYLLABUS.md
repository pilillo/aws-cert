# MLA-C02 syllabus map

> The task statements below are condensed from the [AWS Certified Machine Learning Engineer – Associate (MLA-C02) exam guide](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/machine-learning-engineer-associate-02.html), © Amazon Web Services, Inc. or its affiliates, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This file is shared under the same license. Changes: task statements shortened and mapped to this trainer's lessons.

Every task statement of the official MLA-C02 exam guide and the lessons that cover it. Use it as a checklist. The guide says that it isn't a complete list of exam content.

## Domain 1: Data Preparation for ML and AI (28%)

| Task | Lessons |
|---|---|
| 1.1 Collect and store data — sources, storage choices, ingestion troubleshooting, streaming, formats, merging, vector databases, text/image/audio data, Feature Store ingestion | [02 Where ML data lives](lessons/02-storage-formats.md), [03 Getting data in](lessons/03-ingestion.md), [04 Transforming data](lessons/04-transform-tools.md), [06 SageMaker Feature Store](lessons/06-feature-store.md), [07 Embeddings and vector stores](lessons/07-vectors-embeddings.md), [08 Preparing documents for RAG and data for fine-tuning](lessons/08-rag-finetune-data.md) |
| 1.2 Transform data and engineer features — Glue, DataBrew, EMR, Data Wrangler, streaming transforms, scaling and encoding, embeddings, tokenization, RAG documents, masking, fine-tuning data | [04 Transforming data](lessons/04-transform-tools.md), [05 Feature engineering](lessons/05-feature-engineering.md), [06 SageMaker Feature Store](lessons/06-feature-store.md), [07 Embeddings and vector stores](lessons/07-vectors-embeddings.md), [08 Preparing documents for RAG and data for fine-tuning](lessons/08-rag-finetune-data.md), [09 Data quality, cleaning and masking](lessons/09-data-quality-privacy.md) |
| 1.3 Validate quality and manage bias — quality rules, labeling, bias metrics, multimodal balance, class imbalance, prompt–response checks, cleaning | [09 Data quality, cleaning and masking](lessons/09-data-quality-privacy.md), [10 Labeling, class imbalance and bias](lessons/10-labeling-bias.md), [08 Preparing documents for RAG and data for fine-tuning](lessons/08-rag-finetune-data.md) |

## Domain 2: ML Model and Foundation Model Development (24%)

| Task | Lessons |
|---|---|
| 2.1 Choose modeling approaches — FM selection, fine-tuning strategies, algorithms, custom vs managed, RAG patterns, performance/latency/cost trade-offs, AI services | [01 Machine learning and foundation models in 5 minutes](lessons/01-ml-foundations.md), [11 Choosing an algorithm](lessons/11-choose-algorithm.md), [12 AWS AI services](lessons/12-ai-services.md), [13 Choosing a foundation model on Amazon Bedrock](lessons/13-choose-fm.md), [16 Prompting, RAG or fine-tuning?](lessons/16-customize-fm.md), [17 Measuring traditional models](lessons/17-ml-metrics.md) |
| 2.2 Train, fine-tune and customize — built-in algorithms, script mode, tuning, distributed training, overfitting and forgetting, ensembles, prompts, retrieval | [11 Choosing an algorithm](lessons/11-choose-algorithm.md), [14 Training on SageMaker AI](lessons/14-training.md), [15 Hyperparameter tuning, overfitting and combining models](lessons/15-tuning-fit.md), [16 Prompting, RAG or fine-tuning?](lessons/16-customize-fm.md) |
| 2.3 Analyze and evaluate — experiments, baselines, shadow variants, explanations, convergence, human evaluation, BLEU/ROUGE/BERTScore, LLM judges, RAG assessment | [15 Hyperparameter tuning, overfitting and combining models](lessons/15-tuning-fit.md), [17 Measuring traditional models](lessons/17-ml-metrics.md), [18 Evaluating generative AI and RAG](lessons/18-genai-eval.md), [19 Experiments, explanations and safe comparisons](lessons/19-experiments-explain.md) |

## Domain 3: Deployment and Orchestration of ML and AI Workflows (24%)

| Task | Lessons |
|---|---|
| 3.1 Deployment infrastructure — targets, multi-model and multi-container, real-time vs batch, FM deployment, external models, agents and protocols, RAG configuration | [20 Four ways to serve predictions](lessons/20-inference-options.md), [21 Many models, containers and targets](lessons/21-endpoints-containers.md), [24 Deploying foundation models](lessons/24-fm-deployment.md), [25 Bedrock Knowledge Bases and retrieval pipelines](lessons/25-knowledge-bases.md), [26 Agents](lessons/26-agents.md) |
| 3.2 Provision and configure resources — on-demand vs provisioned, IaC, containers, VPC endpoints, SDKs, scaling metrics, knowledge bases, agent state, GPU scaling | [21 Many models, containers and targets](lessons/21-endpoints-containers.md), [22 Auto scaling, GPUs and instance choice](lessons/22-autoscaling.md), [23 VPC, infrastructure as code and deployment SDKs](lessons/23-network-iac.md), [24 Deploying foundation models](lessons/24-fm-deployment.md), [25 Bedrock Knowledge Bases and retrieval pipelines](lessons/25-knowledge-bases.md), [27 Agent memory, sessions and versions](lessons/27-agent-state.md) |
| 3.3 Orchestration and CI/CD — rollouts and rollback, Code* services, jobs, testing, retraining, versions, prompts, agent pipelines, knowledge base refresh | [28 ML pipelines, retraining and Model Registry](lessons/28-pipelines-registry.md), [29 CI/CD, safe rollouts and prompt versions](lessons/29-cicd.md), [27 Agent memory, sessions and versions](lessons/27-agent-state.md), [25 Bedrock Knowledge Bases and retrieval pipelines](lessons/25-knowledge-bases.md) |

## Domain 4: Operating, Monitoring, and Securing ML and AI Solutions (24%)

| Task | Lessons |
|---|---|
| 4.1 Monitor models and inference — GenAI observability, anomalies, distribution changes, A/B testing, agent failures, FM performance | [30 Drift](lessons/30-drift.md), [31 Watching live models](lessons/31-online-testing.md), [32 Observing foundation models and agents](lessons/32-genai-observability.md), [18 Evaluating generative AI and RAG](lessons/18-genai-eval.md) |
| 4.2 Optimize cost and performance — instance families, troubleshooting tools, dashboards, capacity, cost tools, purchasing options, FM and agent cost, tokens, embeddings | [22 Auto scaling, GPUs and instance choice](lessons/22-autoscaling.md), [31 Watching live models](lessons/31-online-testing.md), [32 Observing foundation models and agents](lessons/32-genai-observability.md), [33 Cost of training and hosting](lessons/33-cost-infra.md), [34 Cost of tokens, agents and vectors](lessons/34-cost-genai.md) |
| 4.3 Secure workloads and endpoints — pipeline scanning, least privilege, IAM, auditing, troubleshooting, network isolation, risks, Bedrock credentials, guardrails | [35 Securing access, networks and pipelines](lessons/35-security-access.md), [36 Guardrails and generative AI risks](lessons/36-guardrails.md), [23 VPC, infrastructure as code and deployment SDKs](lessons/23-network-iac.md) |

## Recent changes the trainer accounts for

Much study material is older than these changes. The trainer teaches the current state, checked against the pages in `sources/`:

- **MLA-C02 replaced MLA-C01**. It adds foundation models, RAG, vector stores, agents and Bedrock throughout. SageMaker Neo, edge deployment and loading training data from EFS or FSx were removed from the task list.
- **No longer open to new customers:** SageMaker **Clarify**, **Debugger**, **Model Monitor**, **Ground Truth** and **Amazon A2I**. The lessons teach the concepts, name the tools, and give AWS's recommended replacements.
- **Amazon Bedrock Agents** is now **Agents Classic**, closed to new customers since July 30, 2026. AWS recommends **Amazon Bedrock AgentCore**.
- **Amazon CodeGuru Reviewer** accepts no new repository associations since November 7, 2025, although the exam guide still names CodeGuru.
- **Amazon Comprehend** topic modeling, event detection and prompt safety classification are closed to new customers.
- SageMaker **real-time payloads** go up to **25 MB** according to the inference options page. Older material says 6 MB, and AWS's feature comparison page still shows it.
- **Lambda** functions can run for up to **30 minutes** (older: 15), and an S3 prefix supports **11,000 GET/HEAD** requests per second (older: 5,500).
- **Data Wrangler** is now part of SageMaker Canvas, and **Amazon QuickSight** is now part of Amazon Quick.

## Not confirmed

The exam guide doesn't state how long the exam takes. The mock exam uses 130 minutes, the duration of MLA-C01, for 65 questions. Check the official exam page before you book.
