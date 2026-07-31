# 📚 Multi-Agent AI Study Assistant

**Personalized learning platform with AI agents for roadmaps, quizzes, tutoring & RAG Q&A.**

---

## 🌟 Features

- **🎯 Learning Analysis**: AI assesses your knowledge gaps and needs
- **🗺️ Smart Roadmaps**: Personalized learning paths with milestones
- **📝 Quiz Generator**: Adaptive assessments with explanations
- **🤖 AI Tutor**: 24/7 explanations adapted to your learning style
- **📄 RAG Q&A**: Upload documents and ask questions with citations
- **🔍 Resource Finder**: AI-curated learning materials

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- Groq API key (free) from [console.groq.com](https://console.groq.com)

### Installation
```bash
pip install -r requirements.txt
cp .env.example .env
# Edit .env: GROQ_API_KEY=your_key_here
```

### Run
```bash
streamlit run app.py
```
Access at `http://localhost:8501`

---

## 🎯 Usage

### Step 1: Choose Subject
Select category: Programming, Mathematics, Science, Languages, Business, or Test Prep

### Step 2: Set Goals
- **Topic**: What to learn (e.g., "Python for Data Science")
- **Level**: Beginner/Intermediate/Advanced/Expert
- **Goal**: What to achieve
- **Time**: Hours per week available
- **Style**: Visual/Auditory/Kinesthetic/Reading-Writing

### Step 3: Get Plan
Click **"Create My Learning Plan"** → AI generates analysis, roadmap & resources

### Step 4: Learn
Use dashboard tabs:
- **📋 Roadmap**: Personalized learning path
- **📚 Resources**: Curated materials
- **❓ Quiz**: Generate practice questions
- **🤖 Tutor**: Ask questions anytime
- **📄 Documents**: Upload & query study materials

---

## 🏗️ Architecture

```
Streamlit App → Agent Handler → 6 Specialized Agents
                              ↓
                    Study Agents + Config + RAG Helper
                              ↓
                         ChromaDB (Vector Store)
```

**Agents**: Analyzer, Roadmap Creator, Quiz Generator, Tutor, Resource Finder, RAG Tutor

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Multi-Agent Framework | Phidata |
| LLM Provider | Groq (OpenAI-compatible) |
| Web UI | Streamlit |
| RAG | LangChain + ChromaDB |
| Embeddings | HuggingFace (local) |
| Search | DuckDuckGo |

---

## 💡 Tips

- **Be specific** with learning goals
- **Upload textbooks** for RAG-powered help
- **Take quizzes** regularly
- **Ask tutor** freely - no dumb questions!

---

## 🐛 Troubleshooting

| Issue | Fix |
|-------|-----|
| Missing modules | `pip install -r requirements.txt` |
| No API key | Set `GROQ_API_KEY` in `.env` |
| Document upload fails | Check PDF size (<50MB) |
| ChromaDB errors | Delete `chroma_db/` and restart |
| Port in use | Use `--server.port 8502` |

---

## 📁 Project Structure

```
.
├── app.py              # Streamlit UI
├── study_agents.py     # Agent definitions
├── agent_handler.py   # Orchestration
├── rag_helper.py      # RAG functionality
├── config.py          # Configuration
├── prompts.yaml       # Agent prompts
└── requirements.txt   # Dependencies
```

---

## 📄 License

Open source for educational purposes.

---

**Happy Learning! 📚✨**
