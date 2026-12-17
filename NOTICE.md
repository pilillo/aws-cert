# Notices: third-party material and trademarks

The [MIT license](LICENSE) covers this repository's code and its original content: lessons, questions, explanations, cheat sheets and diagrams. It doesn't cover the third-party material listed below, which keeps its own license.

## Material included in this repository

| What | Where | Owner and license |
|---|---|---|
| Copies of AWS documentation pages, converted to plain text | `*/sources/*.txt` | © Amazon Web Services, Inc. or its affiliates. [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), per the [AWS Site Terms](https://aws.amazon.com/terms/). See each folder's `sources/README.md`. |
| Short quotations from AWS documentation, used to check facts | `*/facts.json` (`quote` fields) | © Amazon Web Services, Inc. or its affiliates. Quotations from docs.aws.amazon.com are under CC BY-SA 4.0, and each one names its source URL. Pages under the general AWS Site Terms (aws.amazon.com) are never downloaded, copied or quoted here: facts that rely on them describe what to check in our own words. |
| Condensed task statements from the official exam guide | `*/SYLLABUS.md` | Adapted from the AWS Certification exam guides on docs.aws.amazon.com, © Amazon Web Services, Inc. or its affiliates, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each `SYLLABUS.md` is shared under CC BY-SA 4.0. |

## Material loaded at runtime (not included)

| What | Loaded from | License |
|---|---|---|
| Hanken Grotesk font | Google Fonts | [SIL Open Font License 1.1](https://openfontlicense.org/) |
| [marked](https://github.com/markedjs/marked) 12.0.2 (Markdown rendering for lessons) | cdnjs | MIT |

[jsdom](https://github.com/jsdom/jsdom) (MIT) and marked are installed only to run `tools/smoke_test.js`; they aren't committed to the repository.

## Facts and wording

The lessons and questions are original writing. The facts they teach come from the AWS documentation (CC BY-SA 4.0), and every checked fact links to its source page in `facts.json`.

## Trademarks

Amazon Web Services, AWS, AWS Certified and the names of AWS services are trademarks of Amazon.com, Inc. or its affiliates. They appear here in plain text only, to identify the exams and services the material is about. This project isn't affiliated with, endorsed by or sponsored by Amazon Web Services, and it uses no AWS logos or badges.
