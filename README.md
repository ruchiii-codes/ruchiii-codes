<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F5AF0,100:2CB67D&height=190&section=header&text=Ruchika%20Vispute&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20LLM%20Applications%20%C2%B7%20RAG&descSize=18&descAlignY=58&animation=fadeIn" alt="Ruchika Vispute, AI Engineer" width="100%" />
</p>

<p align="center">
  <b>I design, ship and debug LLM applications end to end, from retrieval pipeline to cloud deployment.</b><br/>
  <sub>Pune, India · B.Tech in Computer Science Engineering · Former AI Intern at Infosys Springboard</sub>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ruchika-vispute/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ruchivispute05@gmail.com"><img src="https://img.shields.io/badge/Email-7F5AF0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://main.d2mxtlhcn93mnr.amplifyapp.com"><img src="https://img.shields.io/badge/Live%20project-2CB67D?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="Live project" /></a>
</p>

---

## About

I'm a Computer Science Engineering graduate who builds **production-minded LLM applications in Python**. My main project is a RAG assistant that I designed and deployed myself, covering hybrid retrieval, a FastAPI backend, a React frontend, and AWS infrastructure with CI/CD.

What I care about most is that the system **stays honest**. I measure retrieval quality instead of eyeballing it, trace failures in production, and add tests so the system falls back safely instead of quietly giving a wrong answer.

<table>
  <tr>
    <td align="center" width="25%"><b>2</b><br/><sub>LLM apps deployed</sub></td>
    <td align="center" width="25%"><b>149</b><br/><sub>offline tests (Video Assistant)</sub></td>
    <td align="center" width="25%"><b>30</b><br/><sub>labelled questions in the retrieval eval</sub></td>
    <td align="center" width="25%"><b>0</b><br/><sub>stored AWS keys (OIDC CI/CD)</sub></td>
  </tr>
</table>

---

## Featured work

### 🧠 WorkMind: AI Enterprise Productivity Assistant
**Multi-tenant RAG assistant on AWS** that answers questions over uploaded documents with cited sources, and acts on Gmail, Google Calendar and GitHub through tool calling.

<sub>`Python` `FastAPI` `React` `PostgreSQL + pgvector` `LangChain` `Langfuse` `Docker` `AWS` `GitHub Actions` `MCP`</sub>

- **Retrieval:** hybrid semantic + BM25 search with cross-encoder reranking, and a distance-ranked fallback that keeps the context size constant
- **Evaluation:** a harness that scores Hit Rate, Precision, Recall and MRR on 30 labelled questions
- **Security:** found and fixed a cross-account data exposure flaw by enforcing JWT-derived identity on every user-scoped endpoint, then locked the fix in with a regression suite
- **Debugging in production:** used Langfuse traces to find follow-ups that lost conversational context and answers that cited sources they hadn't used, then added tests that enforce a safe fallback
- **Infrastructure:** Elastic Beanstalk (Docker), RDS PostgreSQL, S3, CloudFront and Amplify; GitHub Actions with OIDC means no stored AWS credentials, and releases are gated by tests, manual approval and post-deploy health checks

**[▶ Live demo](https://main.d2mxtlhcn93mnr.amplifyapp.com)** · **[Source](https://github.com/ruchiii-codes/AI-Enterprise-Productivity-Assistant)**

### 🎬 AI Video Assistant: Video Summarization & RAG Chat
Turns a YouTube video or an uploaded recording into a title, summary, action items, key decisions and open questions, then lets you **chat with the transcript**.

<sub>`Python` `LangChain` `Groq` `Whisper` `Sarvam AI` `ChromaDB` `Streamlit` `Docker` `GitHub Actions`</sub>

- **Multilingual speech-to-text:** English with local Whisper, Hinglish translated with Sarvam AI, and map-reduce summaries via Groq and LangChain
- **Grounded RAG chat:** MiniLM embeddings and ChromaDB with a separate in-memory index per browser session; if the answer isn't in the transcript, it says so
- **Reliability:** one shared pipeline for the web app and the CLI, API key and audio-length checks before any slow work, and **149 offline pytest tests** with mocked AI services
- **CI/CD:** Ruff, pytest, and a Docker build plus smoke test; the tested image is published to GHCR, and the app is deployed on Streamlit Community Cloud with CPU-only PyTorch

**[▶ Live demo](https://ruchiii-codes-ai-video-assistant-app-kwkiho.streamlit.app/)** · **[Source](https://github.com/ruchiii-codes/AI-Video-Assistant)**

---

## Experience

**AI Intern · Infosys Springboard** <sub>· Remote · Feb 2025 – Mar 2025</sub><br/>
Built [**From Alt Text to Real Context**](https://github.com/ruchiii-codes/From-Alt-text-to-Real-Context-with-AI), an image-understanding system that turns a single upload into context-aware alt text, SEO copy and social captions.

- Chained **DETR** object detection into **BLIP** captioning so that descriptions name the objects actually in the image, with **Gemini** generating the downstream text
- Served it as a **Flask** app with JSON endpoints, plus colour and composition analysis, DICOM medical-image support, and spoken output via gTTS for accessibility

---

## Other projects

| Project | Highlights |
|---|---|
| [AI Research Agent](https://github.com/ruchiii-codes/AI_Agent) | LangChain agent that chooses between web search and Wikipedia; output is validated with Pydantic |
| [Maintenance RAG Assistant](https://github.com/ruchiii-codes/Maintenance-RAG-Assistant) | FAISS + sentence-transformers Q&A that answers only from its documents and declines otherwise |
| [AI Chatbot](https://github.com/ruchiii-codes/AI-Chatbot) | Flask + Ollama (Llama 3) chatbot with selectable personas and conversation memory |
| [ApnaCart](https://github.com/ruchiii-codes/Apna_Cart_By_Reactjs) · [RAG bot](https://github.com/ruchiii-codes/RAG_CHATBOT) | A React cart app ([live](https://apna-cart-by-reactjs.vercel.app)), plus a FAISS + Hugging Face chatbot that answers questions about it |

---

## Skills

| Area | Tools & techniques |
|---|---|
| **AI & LLM engineering** | RAG, hybrid retrieval, parent-child chunking, cross-encoder reranking, query rewriting, HyDE, retrieval evaluation, agents & tool calling, MCP, prompt engineering |
| **AI tooling** | LangChain, Hugging Face, sentence-transformers, pgvector, ChromaDB, FAISS, OpenRouter, Groq, Langfuse |
| **Backend & data** | FastAPI, Flask, Streamlit, REST APIs, Pydantic, SQLAlchemy, Alembic, PostgreSQL, SQLite, JWT, OAuth 2.0 |
| **Cloud & DevOps** | AWS, Docker, GitHub Actions, GitHub OIDC, GitHub Container Registry |
| **ML & testing** | PyTorch, Transformers (BLIP, DETR), OpenCV, NLTK, pytest, Ruff |
| **Languages** | Python, SQL, JavaScript, React, C, C++, HTML, CSS |

---

## Education & certifications

🎓 **B.Tech, Computer Science Engineering**: PCET's Nutan College of Engineering and Research, Pune <sub>· 2022 – 2026</sub>

📜 **Postman Student Expert**: API Fundamentals<br/>
📜 **Tata iQ GenAI Powered Data Analytics Virtual Experience**: Forage<br/>
📜 **Deloitte Data Analytics Virtual Experience Program**: Forage

---

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ruchiii-codes&layout=compact&langs_count=6&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=2CB67D" alt="Top languages" />
  <img height="150" src="https://streak-stats.demolab.com?user=ruchiii-codes&theme=tokyonight&hide_border=true&background=0d1117&ring=7F5AF0&fire=2CB67D&currStreakLabel=2CB67D" alt="GitHub streak" />
</p>

<p align="center">
  <sub>Open to conversations about AI engineering · <a href="https://www.linkedin.com/in/ruchika-vispute/">LinkedIn</a> · <a href="mailto:ruchivispute05@gmail.com">ruchivispute05@gmail.com</a></sub>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F5AF0,100:2CB67D&height=110&section=footer" alt="" width="100%" />
