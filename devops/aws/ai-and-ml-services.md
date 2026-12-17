# AWS AI & Machine Learning Services (SAA-C03)

For the **SAA-C03** exam, you do **not** need to build or tune ML models—you need to know **which managed AWS AI/ML service** fits a given architectural requirement.

---

## The AWS AI/ML Stack Layers

AWS organizes AI/ML services into three layers based on the level of ML expertise and customization required:

```text
+-------------------------------------------------------------------+
|  1. Generative AI Platform       | Amazon Bedrock (Foundation     |
|                                  | Models, RAG, Agents, Guardrails)|
+-------------------------------------------------------------------+
|  2. Pre-Trained AI Services      | Rekognition, Textract,         |
|     (No ML expertise required)   | Comprehend, Transcribe, Polly, |
|                                  | Translate, Lex, Kendra         |
+-------------------------------------------------------------------+
|  3. Custom ML Platform           | Amazon SageMaker AI            |
|     (Build, train, tune, deploy) | (Notebooks, Training, Endpoints)|
+-------------------------------------------------------------------+
```

### Layer Comparison

| Layer | Service(s) | ML Expertise Needed | Infrastructure Management | Best For |
| --- | --- | --- | --- | --- |
| **Generative AI** | **Amazon Bedrock** | Low | Fully serverless (no GPU management) | Accessing Foundation Models via API with RAG Knowledge Bases, Agents, and Guardrails |
| **Pre-Trained AI** | Rekognition, Textract, Comprehend, Transcribe, Polly, Translate, Lex, Kendra | None (API calls) | Fully managed | Ready-made vision, OCR, NLP, speech, translation, chatbot, and enterprise search tasks |
| **Custom ML** | **Amazon SageMaker AI** | High (data scientists / ML engineers) | Managed notebooks, training clusters, and endpoints | Building, training, tuning, and hosting custom ML models at scale |

---

## 1. Generative AI Platform

* **Amazon Bedrock**: Fully managed, serverless service providing API access to leading **Foundation Models (FMs)** (Anthropic Claude, Amazon Nova/Titan, Meta Llama, etc.) for generative AI applications, with **Knowledge Bases (RAG)**, **Agents**, and **Guardrails**—without managing GPU infrastructure.

---

## 2. Pre-Trained Managed AI Services (No ML Expertise Required)

### Vision & Document Processing

| Service | Capability | Typical Exam Scenario |
| --- | --- | --- |
| **Amazon Rekognition** | Computer vision (images & video) | Detect objects, scenes, faces, celebrities, text in images, or **moderate inappropriate content** |
| **Amazon Textract** | Document OCR & form/table extraction | Extract structured text, tables, and key-value pairs from **scanned PDFs, invoices, and tax forms** |

### Language, Speech & Translation

| Service | Capability | Typical Exam Scenario |
| --- | --- | --- |
| **Amazon Comprehend** | Natural Language Processing (NLP) | Analyze customer reviews for **sentiment**, extract entities/key phrases, or detect/redact **PII** (*Comprehend Medical* for clinical text) |
| **Amazon Translate** | Neural machine translation | Translate text/documents between languages in real time or batch |
| **Amazon Transcribe** | Speech-to-Text (ASR) | Convert call center audio or video soundtracks into text transcripts (supports **PII redaction** & **multi-speaker identification**) |
| **Amazon Polly** | Text-to-Speech (TTS) | Convert written articles/text into lifelike spoken audio (supports **SSML** & **lexicons**) |

### Conversational AI, Search & Recommendations

| Service | Capability | Typical Exam Scenario |
| --- | --- | --- |
| **Amazon Lex** | Conversational AI (chatbots & voice) | Build interactive voice/text chatbots (same engine as Alexa; integrates with **Amazon Connect** & **Lambda**) |
| **Amazon Kendra** | Intelligent enterprise search | Natural-language search across internal repositories (**S3, SharePoint, Confluence, RDS**) |
| **Amazon Personalize** *(out of scope on SAA-C03)* | Real-time recommendations | Managed service for personalized product recommendations and content ranking *(listed as out-of-scope on SAA-C03)* |

### Key Exam Distinctions

* **Rekognition vs. Textract**: Use **Rekognition** for general image/video analysis (objects, faces, moderation). Use **Textract** for extracting structured forms, tables, and key-value pairs from documents (PDFs, invoices, tax forms).
* **Transcribe vs. Polly**: **Transcribe** converts **Speech → Text** (ASR). **Polly** converts **Text → Speech** (TTS).
* **Comprehend vs. Translate**: **Comprehend** analyzes meaning, sentiment, entities, and PII inside text. **Translate** converts text from one language to another.

---

## 3. Custom ML Platform

* **Amazon SageMaker AI**: End-to-end managed platform for data scientists and developers to **build, train, tune, and deploy** custom machine learning models at scale (managed notebooks, distributed training jobs, and hosted inference endpoints).
