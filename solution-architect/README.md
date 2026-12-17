# SAA-C03 sprint trainer

A free, single-page study tool for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam, written for people with little or no AWS experience and built for short study sessions.

## How it works

- **Learn first.** 34 illustrated micro-lessons (3–5 minutes each), grouped by the four exam domains. Each has a diagram, the key numbers, common exam traps and a recap, and ends with a quiz on the same topic. The lessons are plain Markdown in [`lessons/`](lessons/), so you can also read them on GitHub.
- **10-question sprints** with an explanation after every answer.
- **Spaced repetition.** Right answers come back after growing intervals; misses come back the same day. If you got one right by luck, press **I guessed**.
- **Mock exam.** 65 questions in 130 minutes, weighted like the real exam (30% secure, 26% resilient, 24% high-performing, 20% cost-optimized), with a score per domain and topic and a review of every miss.
- **Exam-style questions.** Mostly scenarios, "choose two" questions, and IAM/S3 policies, NACL tables and configs to read. The right answer isn't given away by being the longest option.
- **Cheat sheets** and **mastery bars** per topic.
- Progress is saved only in your browser (localStorage). No accounts, no tracking.

The bank has 341 original questions across 15 topics. [SYLLABUS.md](SYLLABUS.md) maps every task statement of the official exam guide to its lessons and lists recent AWS changes that the trainer accounts for.

| Exam domain | Weight | Mock questions | Topics |
|---|---|---|---|
| Design Secure Architectures | 30% | 20 | IAM & multi-account, VPC & network security, encryption, data protection & security services |
| Design Resilient Architectures | 26% | 17 | Messaging/events/APIs, serverless & containers & managed services, HA, DR & DNS, monitoring, operations & governance |
| Design High-Performing Architectures | 24% | 16 | Storage, EC2 & Auto Scaling, databases & caching, edge & networking, analytics & migration |
| Design Cost-Optimized Architectures | 20% | 13 | Storage, compute & cost tools, network & databases |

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

Not affiliated with, endorsed by, or sponsored by Amazon Web Services. AWS and the AWS certification names are trademarks of Amazon.com, Inc. or its affiliates. All questions are original practice material written from public AWS documentation. They are **not** real exam questions, and passing them doesn't guarantee passing the exam. Check the official [exam guide](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-associate-03/solutions-architect-associate-03.html).
