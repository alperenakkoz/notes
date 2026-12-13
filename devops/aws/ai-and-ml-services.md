# AWS AI & Machine Learning Services (SAA-C03)

For the **SAA-C03** exam, you do **not** need to build or tune ML models—you need to know **which managed AWS AI/ML service** fits a given architectural requirement.

---

## Pre-Trained Managed AI Services (No ML Expertise Required)

| Service | Capability | Typical Exam Scenario |
| --- | --- | --- |
| **Amazon Rekognition** | Computer vision (images & video) | Detect objects, scenes, faces, celebrities, text in images, or **moderate inappropriate content** |
| **Amazon Textract** | Document OCR & form/table extraction | Extract structured text, tables, and key-value pairs from **scanned PDFs, invoices, and tax forms** |
| **Amazon Comprehend** | Natural Language Processing (NLP) | Analyze customer reviews for **sentiment**, extract entities/key phrases, or detect/redact **PII** (*Comprehend Medical* for clinical text) |
| **Amazon Transcribe** | Speech-to-Text (ASR) | Convert call center audio or video soundtracks into text transcripts (supports PII redaction & multi-speaker identification) |
| **Amazon Polly** | Text-to-Speech (TTS) | Convert written articles/text into lifelike spoken audio (supports SSML & lexicons) |
| **Amazon Translate** | Neural machine translation | Translate text/documents between languages in real time or batch |
| **Amazon Lex** | Conversational AI (chatbots & voice) | Build interactive voice/text chatbots (same engine as Alexa; integrates with Amazon Connect & Lambda) |
| **Amazon Kendra** | Intelligent enterprise search | Natural-language search across internal repositories (S3, SharePoint, Confluence, RDS) |
| **Amazon Personalize** *(out of scope on SAA-C03)* | Real-time recommendations | Managed service for personalized product recommendations and content ranking (listed as out-of-scope on SAA-C03). |

---

## Custom ML & Generative AI Platforms

* **Amazon SageMaker AI**: End-to-end managed platform for data scientists and developers to **build, train, tune, and deploy** custom machine learning models at scale (notebooks, training jobs, hosted inference endpoints).
* **Amazon Bedrock**: Fully managed, serverless service providing API access to leading **Foundation Models (FMs)** (Anthropic Claude, Amazon Nova/Titan, Meta Llama, etc.) for generative AI applications, with **Knowledge Bases (RAG)**, **Agents**, and **Guardrails** without managing GPU infrastructure.
