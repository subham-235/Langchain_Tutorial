<div align="center">

<!-- Animated Wave Header -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,45:4f46e5,100:06b6d4&height=210&section=header&text=LangChain%20%26%20LangGraph%20Lab&fontSize=44&fontColor=ffffff&fontAlignY=38&animation=fadeIn&desc=From%20Data%20Ingestion%20%E2%86%92%20RAG%20%E2%86%92%20Agentic%20AI%20%E2%86%92%20Production%20Apps&descAlignY=60&descSize=17" alt="LangChain and LangGraph Lab Banner"/>

<!-- Animated Typing Tagline -->
<a href="https://github.com/subham-235/Langchain_Tutorial">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&multiline=false&width=760&height=42&lines=Hands-on+LangChain+v1+%26+LangGraph+Crash+Course+%F0%9F%9A%80;Powered+by+Groq+%E2%80%A2+Google+Gemini+%E2%80%A2+Ollama+%E2%80%A2+HuggingFace;Multimodal+RAG+%E2%80%A2+Multi-Agent+Systems+%E2%80%A2+LangGraph+Studio;Conversational+PDF+Chatbots+with+Memory+%26+LangSmith+Tracing" alt="Typing SVG"/>
</a>

<br/>

<!-- Animated / Crisp Repo Badges -->
<p>
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11"/>
  <img src="https://img.shields.io/badge/LangChain-1.7.0-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain 1.7.0"/>
  <img src="https://img.shields.io/badge/LangGraph-1.3.4-4F46E5?style=for-the-badge&logo=graphql&logoColor=white" alt="LangGraph 1.3.4"/>
  <img src="https://img.shields.io/badge/Groq-openai%2Fgpt--oss--120b-F55036?style=for-the-badge&logo=zap&logoColor=white" alt="Groq"/>
  <img src="https://img.shields.io/badge/Gemini-2.5%20Flash-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/>
</p>
<p>
  <img src="https://img.shields.io/badge/FAISS%20%26%20Chroma-Vector%20Stores-7C3AED?style=flat-square" alt="Vector Stores"/>
  <img src="https://img.shields.io/badge/Streamlit-1.68.0-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/FastAPI-LangServe-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/HuggingFace-MiniLM%20%26%20CLIP-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="HuggingFace"/>
  <img src="https://img.shields.io/badge/LangSmith-Traced-0EA5E9?style=flat-square" alt="LangSmith"/>
  <img src="https://img.shields.io/github/last-commit/subham-235/Langchain_Tutorial?style=flat-square&color=10B981" alt="Last Commit"/>
</p>

<br/>

<!-- Animated Local SVG Pipeline Diagram -->
<img src="./assets/rag-flow.svg" alt="Animated End-to-End RAG and Agentic LangGraph Pipeline" width="100%"/>

</div>

<br/>

## 🌈 Overview

A complete, hands-on learning repository covering modern **LangChain v1** and **LangGraph** workflows — updated to run cleanly with **Groq**, **Google Gemini**, **Ollama**, and local **HuggingFace / CLIP** embeddings.

Every folder builds up step by step, from loading raw text and PDFs all the way to **multimodal vision RAG**, **multi-agent supervisors**, **human-in-the-loop approvals**, **LangGraph Studio debugging**, and **Streamlit + FastAPI deployment**.

---

## 🗂️ Repository Roadmap

| # | Folder | What's Inside |
| :-: | --- | --- |
| **01** | `1.1-openai/` | Getting started & simple RAG app (`1.1.1-GettingStarted.ipynb`, `1.1.2-Simpleapp.ipynb`) |
| **02** | `1.2-ollama/` | Ollama notebook + Streamlit demo with `gemma:2b` (`app.py`) |
| **03** | `3.2-DataIngestion/` | Document loaders — Text, PDF, Web, ArXiv, Wikipedia (`speech.txt`, `attention.pdf`, `records.xml`) |
| **04** | `3.3-Data Trnasformer/` | Splitters — `RecursiveCharacter`, `Character`, `HTMLHeader`, `RecursiveJson` |
| **05** | `4-Embeddings/` | Embeddings with OpenAI, Ollama, and HuggingFace (`all-MiniLM-L6-v2`) |
| **06** | `5-VectorStore/` | Vector databases with **FAISS** and **Chroma** |
| **07** | `6-NewOne/` | Duplicate starter copies of `1.1-openai/` and `1.2-ollama/` |
| **08** | `7-GroqChatbot/` | LCEL translation chain with Groq, **FastAPI + LangServe** (`serve.py`), and Streamlit client (`client.py`) |
| **09** | `8-ChatBotWithHistory/` | Stateful chatbots, vector retrievers, and conversational RAG (`conversationqa.ipynb`) |
| **10** | `9-Langchain_Updated/` | **LangChain v1** notebooks updated for Groq & Gemini: agents, model integration, tools, messages, structured output, summarization & HITL middleware |
| **11** | `10-Langraph/` | **Agentic LangGraph Crash Course**: basic chatbot + Tavily, human-in-the-loop interrupts, LangGraph Studio debugging, multimodal CLIP + FAISS + Groq vision RAG, and multi-agent supervisor |
| **12** | `11-QnA_Chatbot/` | Interactive Streamlit Q&A chatbots — **Groq** (`2-OpenAI Chatbot/app.py`, LangSmith traced) & **Ollama** (`3-Ollama Chatbot/app.py`) |
| **13** | `12-RAG_QnA_Chatbot/` | Research paper **RAG Document Q&A** apps (`app_huggingfaceembedding.py`, `main.py`) with FAISS, HuggingFace embeddings & Groq |
| **14** | `13-ChatbotWithHistory/` | **Conversational PDF Q&A** Streamlit app with upload, Chroma, session memory & empty-PDF guard (`4.1-RAG Q&A Conversation/app.py`) |

---

## ⚡ Quick Start

<details open>
<summary><b>1. Activate your Python 3.11 environment</b></summary>

<br/>

Using **conda** (`venv311`):
```cmd
conda activate C:\Users\deysu\OneDrive\Desktop\GenAi\Langchain\venv311
```

Or create a fresh virtual environment:
```bash
python -m venv venv311
# Windows (PowerShell)
.\venv311\Scripts\Activate.ps1
# macOS / Linux
source venv311/bin/activate
```
</details>

<details>
<summary><b>2. Install dependencies</b></summary>

<br/>

```bash
pip install -r requirements.txt
pip install -r 7-GroqChatbot/requirements.txt
pip install langchain-google-genai langchain-tavily "langgraph-cli[inmem]"
```
</details>

<details>
<summary><b>3. Configure <code>.env</code> (root folder)</b></summary>

<br/>

Create a `.env` file in the repository root *(automatically ignored by `.gitignore`)*:

```env
# LLM & Search Providers
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key
TAVILY_API_KEY=your_tavily_api_key
HF_TOKEN=your_huggingface_token

# Optional (legacy notebooks)
OPENAI_API_KEY=your_openai_api_key

# LangSmith Observability (LANGSMITH_* takes precedence in langsmith 0.18+)
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=TestProject
LANGCHAIN_API_KEY=your_langsmith_api_key
LANGCHAIN_PROJECT=GenAIWithOpenAi
```

> ⚠️ Never commit `.env`, uploaded PDFs (`temp.pdf`), or notebook outputs containing API keys.
</details>

---

## 🚀 Running the Apps

Activate `venv311` first so short commands (`streamlit`, `langgraph`) work anywhere.

| App | Command |
| --- | --- |
| **Ollama + Streamlit Demo** | `streamlit run 1.2-ollama/app.py` |
| **Groq Q&A Chatbot (LangSmith Traced)** | `cd "11-QnA_Chatbot/2-OpenAI Chatbot" && streamlit run app.py` |
| **RAG Document Q&A (FAISS + HF)** | `cd "12-RAG_QnA_Chatbot/4-RAG Document Q&A" && streamlit run main.py` |
| **Conversational PDF Q&A (Chroma + History)** | `cd "13-ChatbotWithHistory/4.1-RAG Q&A Conversation" && streamlit run app.py` |
| **FastAPI + LangServe Server** | `python 7-GroqChatbot/serve.py` *(exposes `/chain` on `127.0.0.1:8000`)* |
| **LangServe Streamlit Client** | `streamlit run 7-GroqChatbot/client.py` |
| **LangGraph Studio (Local Dev)** | `cd "10-Langraph/Agentic-LanggraphCrash-course-main/3-Debugging" && langgraph dev` |

> **Windows tip:** If `venv311\Scripts` isn't on `PATH`, prefix commands with `C:\Users\deysu\OneDrive\Desktop\GenAi\Langchain\venv311\Scripts\`.

---

## 🧠 Verified Models & Compatibility Notes

<img align="right" src="https://img.shields.io/badge/Tested%20on-venv311%20%7C%20Python%203.11.18-0f172a?style=flat-square&logo=python&logoColor=38BDF8" alt="Tested environment"/>

| Use Case | Model | Notes |
| --- | --- | --- |
| **Text, Tools, Agents & RAG** | `groq:openai/gpt-oss-120b` | Active replacement for decommissioned `llama3-8b-8192`, `llama-3.1-8b-instant`, and `Gemma2-9b-It` |
| **Multimodal / Vision RAG** | `groq:qwen/qwen3.8-27b` | Native `image_inputs: True` (max 3 images/request, 2,048 input tokens/image) |
| **Alternative Cloud LLM** | `google_genai:gemini-2.5-flash` | Used in `9-Langchain_Updated/updatedlangchain/2-modelintegration.ipynb` |
| **Local Embeddings** | `all-MiniLM-L6-v2` | Free local HuggingFace sentence embeddings |
| **Unified Image + Text Embeddings** | `openai/clip-vit-base-patch32` | Free local HuggingFace CLIP model (no OpenAI key required) |

### Key Package Versions (`venv311`)
- `langchain 1.7.0` · `langchain-core 1.9.5` · `langchain-classic 1.1.0` · `langchain-groq 1.2.1`
- `langchain-google-genai 4.6.1` · `langchain-huggingface 1.3.0` · `langchain-chroma 1.2.0` · `langchain-tavily 0.2.18`
- `langgraph 1.3.4` · `langgraph-cli 0.5.2` · `transformers 5.27.1` · `streamlit 1.68.0` · `opentelemetry-* 1.45.3`

### Important Migration Fixes Included
- **`langchain.chains` → `langchain_classic.chains`** in LangChain 1.x RAG apps (`conversationqa.ipynb`, `12-RAG_QnA_Chatbot/`, `13-ChatbotWithHistory/`).
- **`langchain.text_splitter` → `langchain_text_splitters`**, **`langchain.prompts` → `langchain_core.prompts`**, and **`langchain.schema.messages` → `langchain_core.messages`**.
- **`transformers 5.x` CLIP output**: `CLIPModel.get_text_features()` / `get_image_features()` return `BaseModelOutputWithPooling` → handled via `.pooler_output`.
- **`langgraph-cli` + `chromadb`**: `opentelemetry-exporter-otlp-proto-grpc` aligned to `1.45.3` so both `langgraph dev` and `langchain_chroma` run with zero conflicts.
- **LangSmith precedence**: `LANGSMITH_*` env vars override legacy `LANGCHAIN_*` vars in `langsmith 0.18+`; `11-QnA_Chatbot/2-OpenAI Chatbot/app.py` sets both so traces land in the intended project.
- **Empty/scanned PDF guard**: `13-ChatbotWithHistory/4.1-RAG Q&A Conversation/app.py` stops gracefully with a helpful message instead of crashing when a PDF has no extractable text.

---

<div align="center">

**Built while exploring GenAI, RAG, and Agentic AI systems**

<a href="https://github.com/subham-235/Langchain_Tutorial/stargazers">
  <img src="https://img.shields.io/github/stars/subham-235/Langchain_Tutorial?style=social" alt="GitHub Stars"/>
</a>
&nbsp;
<a href="https://github.com/subham-235/Langchain_Tutorial/network/members">
  <img src="https://img.shields.io/github/forks/subham-235/Langchain_Tutorial?style=social" alt="GitHub Forks"/>
</a>

<!-- Animated Wave Footer -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,55:4f46e5,100:0f172a&height=120&section=footer" alt="Footer Wave"/>

</div>
