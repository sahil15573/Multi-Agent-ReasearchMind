# ResearchMind– Multi-Agent AI Research System

An advanced **Multi-Agent AI Research System** built using **LangChain**, **LCEL Runnables**, **Mistral AI**, **Tavily Search**, **BeautifulSoup** and **Streamlit**.

This system simulates a collaborative AI research workflow where multiple specialized agents work together to:
- search the web
- scrape detailed content
- generate structured research reports
- critically review the final output

Designed as a modern AI engineering project showcasing:
- Multi-Agent Architectures
- Tool Calling
- LCEL Pipelines
- AI Research Automation
- Streamlit Deployment
- Real-world LLM Orchestration

---

# 🚀 Live Demo

🌐 **Live App:**  
https://multi-agent-reasearchmind-dntzh9f8zas2kkxnkzke4o.streamlit.app/

---

# 🧠 System Architecture

The application consists of 4 AI components working sequentially:

```text
User Topic
   ↓
Search Agent
   ↓
Reader Agent
   ↓
Writer Chain
   ↓
Critic Chain
   ↓
Final Research Report
```

---

# ⚡ Features

## 🔍 Search Agent
- Uses Tavily Search API
- Finds recent and reliable web information
- Extracts useful URLs and summaries

## 📄 Reader Agent
- Uses BeautifulSoup web scraping
- Extracts clean readable content from webpages
- Removes unnecessary HTML elements

## ✍️ Writer Chain
- Generates a professional research report
- Produces:
  - Introduction
  - Key Findings
  - Conclusion
  - Sources

## 🧐 Critic Chain
- Reviews the generated report
- Provides:
  - Score
  - Strengths
  - Areas to Improve
  - Final Verdict

## 🎨 Modern Streamlit UI
- Animated AI workflow interface
- Real-time pipeline visualization
- Downloadable research reports
- Clean futuristic UI design

---

# 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core Programming |
| LangChain | Agent Framework |
| LCEL Runnables | AI Pipeline Orchestration |
| Mistral AI | LLM Provider |
| Tavily API | Web Search |
| BeautifulSoup | Web Scraping |
| Streamlit | Frontend UI |

---

# 📂 Project Structure

```bash
Multi-Agent-ResearchMind/
│
├── app.py               # Streamlit frontend
├── agents.py            # AI agents + chains
├── pipeline.py          # Research pipeline orchestration
├── tools.py             # Tavily + BeautifulSoup tools
├── requirements.txt     # Dependencies
├── .env                 # API keys
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/sahil15573/Multi-Agent-ResearchMind.git
cd Multi-Agent-ResearchMind
```

---

## 2️⃣ Create Virtual Environment

### Windows

```bash
py -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
py -m pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create a `.env` file in the root directory:

```env
MISTRAL_API_KEY=your_mistral_api_key
TAVILY_API_KEY=your_tavily_api_key
```

---

# ▶️ Run the Application

```bash
py -m streamlit run app.py
```

---

# 🧩 AI Workflow

## Step 1 — Search Agent
Searches the web for relevant information using Tavily.

## Step 2 — Reader Agent
Scrapes and extracts meaningful content from selected URLs.

## Step 3 — Writer Chain
Generates a complete research report using LCEL pipelines.

## Step 4 — Critic Chain
Evaluates the quality of the generated report.

---

# 🧠 Why This Project Is Different

Unlike simple chatbot projects, this system demonstrates:

✅ Multi-Agent Collaboration  
✅ Tool-Augmented AI Systems  
✅ Real-time Web Research  
✅ AI Report Generation  
✅ LCEL Runnable Pipelines  
✅ Streamlit Cloud Deployment  
✅ LangChain Agent Orchestration  
✅ Modular AI Architecture  

This project resembles production-style AI research workflows used in modern AI systems.

---

# 🌐 Deployment

The application is deployed using **Streamlit Community Cloud**.

---

# 📈 Future Improvements

- Add memory-enabled agents
- Multi-source parallel scraping
- Vector database integration
- RAG-based research memory
- PDF export support
- Async agent execution
- Research summarization agent
- Citation verification system

---

# 🤝 Contributing

Contributions are welcome.

If you'd like to improve the project:
1. Fork the repository
2. Create a new branch
3. Commit changes
4. Open a pull request

---

# 📜 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

## Sahil Kumar
## sahilkr.15573@gmail.com

AI/GenAI Developer passionate about:
- Multi-Agent Systems
- LLM Applications
- AI Automation
- Research AI
- LangChain & LangGraph

---

# ⭐ Support

If you found this project helpful:

⭐ Star the repository  
🍴 Fork the project  
📢 Share it with others

---

# 🔥 Final Note

This project was built to explore how multiple AI agents can collaborate like a real research team using modern LLM orchestration techniques.

It combines:
- reasoning
- tool usage
- web research
- report generation
- AI critique

into one unified intelligent workflow.
