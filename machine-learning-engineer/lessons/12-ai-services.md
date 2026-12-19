# AWS AI services: ready-made models

**Why it matters:** "least development effort" usually means an AI service. You need to match the job to the name and know where each one stops.

<div class="dia"><svg viewBox="0 0 640 66" role="img" aria-label="A call centre pipeline: Transcribe turns audio into text, Comprehend finds sentiment, and a Bedrock model writes the summary."><rect class="b" x="10" y="8" width="136" height="46"/><text x="22" y="27">Call audio</text><text x="22" y="45" class="m">S3</text><line class="ln" x1="146" y1="31" x2="172" y2="31"/><path class="f" d="M164 27L172 31L164 35z"/><rect class="y" x="172" y="8" width="136" height="46"/><text x="184" y="27" class="ty">Transcribe</text><text x="184" y="45" class="ty">speech to text</text><line class="ln" x1="307" y1="31" x2="333" y2="31"/><path class="f" d="M326 27L333 31L326 35z"/><rect class="y" x="333" y="8" width="136" height="46"/><text x="345" y="27" class="ty">Comprehend</text><text x="345" y="45" class="ty">sentiment</text><line class="ln" x1="468" y1="31" x2="494" y2="31"/><path class="f" d="M488 27L494 31L488 35z"/><rect class="b" x="494" y="8" width="136" height="46"/><text x="506" y="27">Bedrock</text><text x="506" y="45" class="m">summary</text></svg></div>

## What each one does
| Service | Job |
|---|---|
| **Amazon Textract** | text, handwriting, **forms, tables** from scanned documents; **Queries** answer "what is the invoice number?" |
| **Amazon Rekognition** | objects, faces, text and **unsafe content** in images and video |
| **Rekognition Custom Labels** | your own objects (a machine part, a logo) from a small set of images |
| **Amazon Comprehend** | entities, sentiment, key phrases, language, PII in text |
| **Amazon Comprehend Medical** | medical conditions and drugs in clinical text |
| **Amazon Transcribe** | speech → text, custom vocabulary, PII redaction |
| **Amazon Polly** | text → speech |
| **Amazon Translate** | translation; **custom terminology** keeps brand names right |
| **Amazon Lex** | voice and text chatbots with defined intents |
| **Amazon Personalize** | product or content **recommendations** |
| **AWS HealthLake** | stores and shares health records in **FHIR** format |

## AI service, foundation model or your own?
1. **AI service**: a common task, little data, little effort, pay per use.
2. **Foundation model on Bedrock**: flexible language or image tasks, and when one model can replace several steps.
3. **Custom training on SageMaker AI**: your own data is the advantage, or you need full control.

Move down the list only when the option above can't meet the requirement. Custom models cost the most to build **and** to run and maintain.

For mixed documents, images, audio and video in one go, **Bedrock Data Automation** extracts structured results from all of them.

## Feature changes to know
Comprehend's **topic modeling**, **event detection** and **prompt safety classification** are closed to new customers. AWS points to Bedrock models for the first two and Bedrock Guardrails for the third.

## Exam traps
- Plain text recognition in a photo: Rekognition. Documents with forms and tables: **Textract**.
- Polly speaks, Transcribe listens, Lex converses.
- Wrong product names in transcripts → a **custom vocabulary**, not a new model.

## Recap
- Try the ready-made service first when the task is common.
- Textract = documents, Rekognition = pictures, Comprehend = meaning of text.
- Custom models only when nothing simpler fits.
