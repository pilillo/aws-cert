# MLA-C02 sprint trainer

A free, single-page study tool for the **AWS Certified Machine Learning Engineer – Associate (MLA-C02)** exam, written for people with little experience in AWS or machine learning and built for short study sessions.

## How it works

- **Learn first.** 36 illustrated micro-lessons (4–6 minutes each), grouped by the four exam domains. Each has a diagram, the key numbers, common exam traps and a recap, and ends with a quiz on the same topic. The lessons are plain Markdown in [`lessons/`](lessons/), so you can also read them on GitHub.
- **10-question sprints** with an explanation after every answer.
- **Spaced repetition.** Right answers come back after growing intervals; misses come back the same day. If you got one right by luck, press **I guessed**.
- **Mock exam.** 65 questions in 130 minutes, weighted like the real exam, with a score per domain and topic and a review of every miss. The exam guide doesn't state the duration, so 130 minutes is taken from the previous version, MLA-C01.
- **Exam-style questions.** Mostly scenarios, with "choose two" questions and small calculations. The right answer isn't given away by being the longest option.
- **Cheat sheets** and **mastery bars** per topic.
- Progress is saved only in your browser (localStorage). No accounts, no tracking.

The bank has 326 original questions across 16 topics. [SYLLABUS.md](SYLLABUS.md) maps every task statement of the official exam guide to its lessons and lists recent AWS changes that the trainer accounts for.

| Exam domain | Weight | Topics |
|---|---|---|
| Data Preparation for ML and AI | 28% | Storage and ingestion, transformation and features, embeddings and data for FMs, quality and bias |
| ML Model and Foundation Model Development | 24% | Choosing models, training and tuning, prompting/RAG/fine-tuning, evaluation |
| Deployment and Orchestration of ML and AI Workflows | 24% | Endpoints and scaling, FM deployment and knowledge bases, agents, pipelines and CI/CD |
| Operating, Monitoring, and Securing ML and AI Solutions | 24% | Drift and monitoring, GenAI observability, cost, security and guardrails |

## Facts are checked against the AWS documentation

Every number and key claim the trainer states — limits, defaults, retention periods, pricing models — is listed in [`facts.json`](facts.json) with the official page it comes from, the exact quote, and the words in the course that state it. The downloaded pages are kept in [`sources/`](sources/) as evidence.

```bash
python3 ../tools/check_facts.py .           # check against the saved pages
python3 ../tools/check_facts.py . --fetch   # download the pages again first
```

A GitHub Action runs the checks on every push and downloads the pages again every Monday, so a changed AWS default fails the build instead of misleading a learner.

## Run it locally

Lessons load with `fetch`, so serve the folder instead of opening the file:

```bash
python3 -m http.server     # from this folder or the repository root
# then open http://localhost:8000
```

## Contributing

Questions, sheets and exam settings are in [`course.json`](course.json). Each question is `[topic, question, [correct…, wrong…], explanation, k?]`: list the correct option(s) first (the app shuffles them) and add `2` as a fifth field for "choose two". Put policies or configs between triple backticks inside the question text. Keep the correct option about as long as the wrong ones. Then rebuild and check:

```bash
python3 ../tools/build.py . --template ../tools/template.html
python3 ../tools/check_facts.py .
```

Don't reword an existing question unless it's wrong: progress is keyed by the question text.

## License

Code and original content are MIT-licensed (see the repository [LICENSE](../LICENSE)). The saved pages in [`sources/`](sources/README.md), the quotations in `facts.json` and the condensed task statements in [SYLLABUS.md](SYLLABUS.md) come from the AWS documentation under CC BY-SA 4.0. See [NOTICE.md](../NOTICE.md).

## Disclaimer

Not affiliated with, endorsed by, or sponsored by Amazon Web Services. AWS and the AWS certification names are trademarks of Amazon.com, Inc. or its affiliates. All questions are original practice material written from public AWS documentation. They are **not** real exam questions, and passing them doesn't guarantee passing the exam. Check the official [exam guide](https://docs.aws.amazon.com/aws-certification/latest/machine-learning-engineer-associate-02/machine-learning-engineer-associate-02.html).
