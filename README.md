# 🎓 CampusKnowledge AI — College Handbook RAG Assistant

<p align="center">
  <img src="https://img.shields.io/badge/Project-Day%2003-6366F1?style=for-the-badge" alt="Day 03">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Google-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Technique-RAG-06B6D4?style=for-the-badge" alt="RAG">
  <img src="https://img.shields.io/badge/Input-PDF%20Documents-F59E0B?style=for-the-badge" alt="PDF">
  <img src="https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge" alt="Status">
</p>

<p align="center">
  <b>Upload Knowledge. Retrieve Insights. Simplify Campus Learning.</b>
</p>

---

## 📌 Project Introduction

**CampusKnowledge AI** is an AI-powered college knowledge assistant that makes academic information easier to store, search, and understand.

Built with **n8n**, **Google Gemini**, and **Retrieval-Augmented Generation (RAG)**, it lets a student upload college documents such as the curriculum, syllabus, or regulations as PDFs, and then ask questions in natural language. The assistant retrieves the relevant content from the uploaded documents before answering.

The project is split into **two connected workflows**:

- 📥 **Knowledge Ingestion:** reads the PDF and stores it in a vector store
- 💬 **RAG Retrieval:** answers questions using the stored knowledge

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | CampusKnowledge AI |
| ⚙️ **Platform** | n8n |
| 💬 **Chat Model** | Google Gemini (`models/gemini-3.5-flash-lite`) |
| 🔢 **Embeddings** | Google Gemini Embeddings |
| 🗄️ **Vector Store** | Simple Vector Store (in-memory) |
| 🗂️ **Memory** | Simple Memory (window buffer) |
| 📄 **Input Format** | PDF |
| 🧩 **Workflows** | 2 (Ingestion + Retrieval) |

---

## 📸 Project Showcase

### 🧩 Workflow 01 — Knowledge Ingestion

<div align="center">
  <img width="1475" height="662" alt="image" src="https://github.com/user-attachments/assets/5ac0245b-6535-418f-8a3c-c9c55686f755" />

</div>

<br>

### 🧩 Workflow 02 — RAG Retrieval

<div align="center">
  <img width="1711" height="653" alt="image" src="https://github.com/user-attachments/assets/6667777e-c80c-4ed2-acd5-c7a0c68b588b" />

</div>

<br>

### 🎬 Full Execution Demo

A walkthrough of uploading a college PDF, then asking questions in the chat.



https://github.com/user-attachments/assets/9505866c-0dcf-44b6-bb13-1c21e68890c7





---

## 🎯 Problem Statement

College academic information is spread across many documents:

- 📘 Curriculum and syllabus documents
- 📜 Academic regulations and examination guidelines
- 📖 Student handbooks
- 🏫 Department-specific information
- 🧾 Course structures and subject details

Finding one specific answer in a long PDF is slow. CampusKnowledge AI converts those documents into searchable knowledge, so students can simply ask.

> **Main challenge:** The assistant must not invent policies, dates, or rules. If the uploaded documents do not contain the answer, it must say so.

---

## 💡 Project Objectives

1. Simplify access to college academic information
2. Convert PDF documents into searchable knowledge
3. Implement document ingestion and retrieval using RAG
4. Enable natural-language interaction with academic documents
5. Maintain conversational context during student interactions
6. Reduce unsupported answers through document-grounded retrieval
7. Practice multi-workflow orchestration in n8n

---

## 🏗️ System Architecture

```mermaid
flowchart TB

    subgraph INGESTION["WORKFLOW 01 - KNOWLEDGE INGESTION"]
        A["Student PDF Upload"]
        B["On Form Submission"]
        C["Extract from File"]
        D["Default Data Loader"]
        E["Google Gemini Embeddings"]
        F[("Simple Vector Store")]

        A --> B
        B --> C
        C --> F
        D -.->|Document Processing| F
        E -.->|Embedding Generation| F
    end

    subgraph RETRIEVAL["WORKFLOW 02 - RAG RETRIEVAL"]
        G["Student Question"]
        H["Chat Trigger"]
        I["AI Agent"]
        J["Google Gemini Chat Model"]
        K["Simple Memory"]
        L["College Handbook Vector Store"]
        N["Google Gemini Embeddings"]
        M["Context-Based Answer"]

        G --> H
        H --> I
        J -.->|Language Model| I
        K -.->|Conversation Context| I
        L -.->|Retrieved Knowledge| I
        N -.->|Query Embedding| L
        I --> M
    end

    F -.->|Shared vector_store_key| L

    classDef input fill:#172554,stroke:#1e3a8a,color:#ffffff
    classDef process fill:#6D28D9,stroke:#4c1d95,color:#ffffff
    classDef model fill:#2563EB,stroke:#1e40af,color:#ffffff
    classDef store fill:#B45309,stroke:#78350f,color:#ffffff
    classDef memory fill:#047857,stroke:#065f46,color:#ffffff
    classDef output fill:#0F766E,stroke:#115e59,color:#ffffff

    class A,B,G,H input
    class C,D,I process
    class E,J,N model
    class F,L store
    class K memory
    class M output
```

> Dotted lines represent AI-specific connections or shared vector-store access, not ordinary sequential execution.

---

## 📥 Workflow 01 — Knowledge Ingestion

**Workflow name:** `Day3 College Handbook - Knowledge ingestion`

**Purpose:** Convert an uploaded academic PDF into searchable vector representations.

### Node-by-Node Explanation

| Node | Responsibility |
|---|---|
| 📝 **On form submission** | Provides a form where the student uploads a college PDF |
| 📄 **Extract from File** | Extracts text from the PDF (pages joined into one text) |
| 📚 **Default Data Loader** | Prepares the extracted content as documents |
| 🔢 **Embeddings Google Gemini** | Converts the document content into vector embeddings |
| 🗄️ **Simple Vector Store** | Inserts the embeddings into the in-memory store |

### Configuration

| Node | Setting | Value |
|---|---|---|
| On form submission | Form Title | College PDF |
| On form submission | Form Description | Student |
| On form submission | File Field | `input_pdf` |
| Extract from File | Operation | PDF |
| Extract from File | Binary Property | `input_pdf` |
| Extract from File | Join Pages | Enabled |
| Simple Vector Store | Mode | Insert |
| Simple Vector Store | Memory Key | `vector_store_key` |

### Execution Flow

1. The student uploads a PDF through the form.
2. **Extract from File** reads the PDF and extracts its text.
3. **Default Data Loader** prepares the content as documents.
4. **Google Gemini Embeddings** generates vectors for the content.
5. **Simple Vector Store** inserts the documents and embeddings under `vector_store_key`.

---

## 💬 Workflow 02 — RAG Retrieval

**Workflow name:** `Day3 RAG-Retrieve Workflow`

**Purpose:** Answer student questions using the knowledge stored by the ingestion workflow.

### Node-by-Node Explanation

| Node | Responsibility |
|---|---|
| 💬 **RAG-Retrieve Workflow** | Chat Trigger that receives student questions |
| 🧠 **AI Agent1** | Coordinates retrieval and answer generation |
| ✨ **Google Gemini Chat Model** | Understands questions and generates responses |
| 🗂️ **Simple Memory** | Maintains a window of recent conversation |
| 📖 **college_HandBook** | Vector store retrieval tool used by the agent |
| 🔢 **Embeddings Google Gemini** | Converts the search query into an embedding |

### Configuration

| Node | Setting | Value |
|---|---|---|
| Google Gemini Chat Model | Model | `models/gemini-3.5-flash-lite` |
| college_HandBook | Mode | Retrieve as Tool |
| college_HandBook | Tool Description | College HandBook |
| college_HandBook | Memory Key | `vector_store_key` |

### 🤖 AI Agent Instructions

The agent is configured as a **College Handbook Assistant** with these rules:

- Use the connected vector store to retrieve relevant information before answering
- Answer using the indexed college handbook documents
- Do not invent policies, dates, eligibility criteria, or academic rules
- Clearly say that the handbook does not contain the answer when nothing relevant is retrieved
- Give clear, concise answers suitable for students

### Execution Flow

1. The student sends a question through the chat interface.
2. The AI Agent receives the question.
3. The agent calls the `college_HandBook` tool to search the vector store.
4. Gemini Embeddings converts the query so similar content can be found.
5. Relevant document content is returned to the agent.
6. Gemini generates an answer from the retrieved context, using memory for follow-ups.

---

## 🔑 The Link Between the Two Workflows

Both workflows use the same vector store key: **`vector_store_key`**

| Workflow | Vector Store Operation |
|---|---|
| 📥 Knowledge Ingestion | Insert |
| 💬 RAG Retrieval | Retrieve as Tool |

This shared key is how the second workflow reads the knowledge written by the first. It works only when both workflows run on the **same n8n instance**.

---

## ❓ Example Student Queries

| Category | Example Question |
|---|---|
| 📘 Curriculum | What subjects are included in the third-year AI and DS curriculum? |
| 📝 Syllabus | Explain the topics covered in Machine Learning Unit 1. |
| 🧪 Examination | What are the examination regulations mentioned in the handbook? |
| 📅 Attendance | What attendance requirements are specified in the uploaded regulations? |
| 📜 Academic Rules | What is the procedure for applying for leave? |
| 📚 Course Information | What are the prerequisites for this subject? |
| 📊 Assessment | Explain the internal assessment guidelines. |
| 🔎 Summary | Summarize the important academic guidelines in the uploaded document. |

> **Note:** These are sample questions, not confirmed college policies. The assistant should answer only when the uploaded documents support it.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation and AI orchestration |
| ✨ **Google Gemini** | Language understanding and answer generation |
| 🔢 **Google Gemini Embeddings** | Document and query embeddings |
| 🗄️ **Simple Vector Store** | In-memory vector storage and retrieval |
| 🔎 **RAG** | Document-grounded question answering |
| 📄 **Extract from File** | PDF text extraction |
| 🧠 **AI Agent** | Coordinating retrieval and response |
| 🗂️ **Simple Memory** | Conversational context |
| 📦 **JSON** | Workflow export and configuration |

---

## 🚀 Installation and Setup

### 📋 Prerequisites

- An n8n instance (local or cloud)
- Google Gemini API credentials
- A college PDF for testing

### Step 1 — Import the Workflows

Import both files into the same n8n instance:

1. `01-knowledge-ingestion.json`
2. `02-rag-retrieval.json`

### Step 2 — Configure Credentials

Select your own Google Gemini API credential in:

- Embeddings Google Gemini (both workflows)
- Google Gemini Chat Model

> 🔐 Never publish API keys or private credentials in the repository.

### Step 3 — Verify the Vector Store Key

Both vector store nodes must use `vector_store_key`. Ingestion uses **Insert** mode and retrieval uses **Retrieve as Tool** mode.

### Step 4 — Upload a Document

Run the ingestion workflow, open the form, and upload a college PDF. Wait for the execution to finish successfully.

### Step 5 — Ask Questions

Open the chat in the retrieval workflow and ask questions about the uploaded document.

---

## ⚠️ Current Implementation and Limitations

| Area | Current Implementation |
|---|---|
| 📄 Document input | PDF upload through an n8n form |
| 🔢 Embeddings | Google Gemini |
| 🗄️ Vector store | Simple Vector Store |
| 💾 Storage | In-memory |
| 🔎 Retrieval | Vector similarity through an AI tool |
| 🗂️ Memory | Window buffer, recent messages only |

### 🔧 Important Technical Considerations

1. **Temporary storage:** The in-memory vector store is lost when n8n restarts. Re-upload the PDF after a restart.
2. **Same instance required:** Both workflows must run on the same n8n instance to share the store.
3. **Uploads accumulate:** Uploading another PDF in Insert mode adds content to the store. It does not replace the earlier document.
4. **No document management:** Deletion, versioning, and duplicate detection are not implemented.
5. **Retrieval quality:** Accuracy depends on PDF text extraction, how the document is split, and embedding quality. Scanned PDFs without selectable text will not extract properly.
6. **No formal citations:** Page-level source references are not implemented.
7. **Memory versus knowledge:** Simple Memory holds the conversation. The vector store holds document knowledge.

---

## 🔮 Future Enhancements

- 🗄️ Persistent vector database (pgvector, Qdrant, or similar)
- ✂️ Better chunking of large documents
- 🏷️ Metadata-based retrieval by department, year, semester, and subject
- 📎 Source citations with document name and page number
- 📚 Multi-document knowledge base
- 🧹 Document updates, deletion, and duplicate detection
- 🔐 Role-based access for students, faculty, and admins
- 📊 Admin dashboard for uploaded documents
- 🧪 Evaluation with Promptfoo and tracing with Langfuse

---

## 🎓 Learning Outcomes

- Building a multi-workflow RAG system in n8n
- PDF ingestion and text extraction
- Embedding generation and semantic search
- Vector store insert and retrieve-as-tool modes
- Connecting an AI Agent with memory and a retrieval tool
- Writing system instructions that reduce unsupported answers

---

## 🎓 Training Journey and Acknowledgement

This is **Day 3** of a **Four-Day Hands-on Agentic AI and n8n Training Journey**.

| Contribution | Name |
|---|---|
| 🎓 **Trainer and Technical Guidance** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

---

## 💭 Project Philosophy

> *Academic knowledge should not remain buried inside documents. It should be accessible, searchable, and understandable through intelligent systems.*

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### 🎓 CampusKnowledge AI

**Making College Knowledge Conversational.**

Built with ❤️ using n8n, Google Gemini & RAG.

⭐ **Thanks for visiting!** ⭐

</div>
