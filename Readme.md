# The Agentic AI Journal

A four-day developer journal documenting my learning journey during the Value Added Course (VAC) on **"Agentic AI Engineering – Building Intelligent, Autonomous and Multi-Agent Systems"** at **Velalar College of Engineering and Technology (VCET), Erode**.

Built with a modern dark-editorial aesthetic inspired by Vercel, Linear, Raycast, and Medium—designed to deploy cleanly on **GitHub Pages**.

---

## Live Site

Deploy via GitHub Pages: [BLOG](https://haridass-7.github.io/4-Days-vac-blog/)

---

## Project Structure

```text
agentic-ai-vac-blog/
├── index.html                        # Main editorial homepage
├── styles.css                        # Shared design system (dark/light mode)
├── script.js                         # Theme toggle, scroll progress, TOC & copy code
├── day-1.html                        # Day 01: Foundations of Generative AI & Agentic AI
├── day-2.html                        # Day 02: Workflow Automation Using n8n
├── day-3.html                        # Day 03: Practical AI Assistants & MCP Integration
├── day-4.html                        # Day 04: Local AI, Promptfoo & Multi-Agent Systems
└── images/
    └── campusmind-architecture.png   # CampusMind 5-Agent Exam Planner workflow diagram
```

---

## Four-Day Journey

| Day | Topic | Highlights |
| :--- | :--- | :--- |
| **Day 01** | Foundations of Generative AI & Agentic AI | LLMs, Transformers, Tokenization, Multimodal AI, RAG, n8n, Zapier |
| **Day 02** | Workflow Automation & AI Agents Using n8n | Nodes, Triggers, Webhooks, REST APIs, RAG Agents, Conversational Memory |
| **Day 03** | Practical AI Assistants & MCP Integration | Course/Research/Handbook Assistants, Embeddings, Vector DB, GitHub MCP (PAT & Bearer Auth) |
| **Day 04** | Local AI, Prompt Evaluation & Multi-Agent Systems | OpenClaw, Ollama (`Qwen3 4B`), Promptfoo, **CampusMind** 5-Agent Exam Planner |

---

## Featured Project: CampusMind

**CampusMind** is a sequential five-agent examination planning system built in **n8n** as the Day 4 capstone project.

- **Repository:** [CampusMind-5-Agent-Exam-Planner](https://github.com/haridass-7/CampusMind-5-Agent-Exam-Planner)
- **Pipeline:** `User Input → Academic Data Agent → Scheduling Agent → Resource Agent → Prediction Agent → Coordinator Agent → Final Output`
- **Agents:**
  1. **Academic Data Agent** (*Haridass P*) — Gemini Model 1, Memory 1, Calculator 1
  2. **Scheduling Agent** (*Kamalesh*) — DeepSeek Chat Model, Memory 2, Day Finder, Google Calendar MCP
  3. **Resource Agent** (*Sanjit*) — Anthropic Chat Model, Memory 3, Calculator 3
  4. **Prediction Agent** (*Lalith*) — OpenAI Chat Model, Memory 4, Clash Checker
  5. **Coordinator Agent** (*Lalith*) — Anthropic Chat Model, Memory 5, Google Drive MCP, Calculator 5

---

## Related Repositories

- [AI-Agent-MCP-Client-](https://github.com/haridass-7/AI-Agent-MCP-Client-) — GitHub MCP Client integration in n8n (HTTP Streamable transport with Bearer Auth)
- [CampusMind-5-Agent-Exam-Planner](https://github.com/haridass-7/CampusMind-5-Agent-Exam-Planner) — Five-agent sequential exam planner workflow in n8n

---

## Features

- Dark / Light theme toggle with `localStorage` persistence
- Sticky navigation bar with animated status indicator and responsive mobile menu
- Reading / scroll progress bar and active Table of Contents tracking on article pages
- One-click **Copy Code** buttons on configuration and pipeline blocks
- Lightweight, framework-free HTML, CSS, and JavaScript (respects `prefers-reduced-motion`)

---

## Author

**Haridass P**  
AI & Data Science Engineering Student  
Velalar College of Engineering and Technology (VCET), Erode

- GitHub: [haridass-7](https://github.com/haridass-7)
- LinkedIn: [haridass-p](https://www.linkedin.com/in/haridass-p)
