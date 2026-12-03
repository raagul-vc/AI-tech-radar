<div align="center">
  <img src="assets/radar-banner.svg" alt="AI Tech Radar — Automated AI Signal & Intelligence Pipeline" width="100%"/>
</div>

# AI Tech Radar

**AI Tech Radar** is an automated intelligence pipeline that monitors the global AI ecosystem by collecting data from research papers, technology news, and GitHub repositories.

The system analyzes this data to detect emerging trends, stores historical metrics, and automatically generates daily AI intelligence briefings via Gemini and Telegram alongside a Streamlit dashboard.

> **Live Dashboard:** [**AI Tech Radar on Hugging Face Spaces**](https://huggingface.co/spaces/raagul-vc/ai-tech-radar) ([open directly](https://raagul-vc-ai-tech-radar.static.hf.space/))

---

## System Architecture

```mermaid
flowchart LR
  A["📡 Collectors<br/>arXiv · AI News RSS · GitHub API"] --> B["🗄️ Storage<br/>PostgreSQL + SQLAlchemy"]
  B --> C["📈 Ranking &amp; Prediction<br/>ranking/ · prediction/ · scikit-learn"]
  C --> D["🧠 Gemini Summarizer<br/>ai/digest.py · google-genai"]
  D --> E["📨 Telegram Bot<br/>delivery/telegram.py"]
  B --> F["📊 Streamlit Dashboard<br/>dashboard/app.py · Plotly"]
```

Scheduled runs execute automatically via **GitHub Actions** (`.github/workflows/radar.yml`) at **08:00 AM IST** and **06:00 PM IST**.

---

# Features

### Automated Data Collection

The system collects AI ecosystem signals from multiple sources:

* **arXiv API** – Latest AI and machine learning papers
* **AI News RSS** – Technology news related to AI
* **GitHub API** – Trending AI repositories

---

### Historical Data Tracking

All collected data is stored in PostgreSQL.

This enables:

* Repository star growth tracking
* Research activity monitoring
* Long-term trend analysis

---

### Trend Detection

The trend engine analyzes stored data to detect:

* Fastest growing AI repositories
* Most active research fields
* Popular AI tools

---

### Daily Intelligence Briefing

The system generates a structured intelligence report containing:

* Fastest growing AI repositories
* Top research topics
* Most popular AI tools
* Important AI news

Example output:

```
AI Tech Radar — Daily Intelligence Brief

Fastest Growing AI Repositories
• huggingface/transformers (+520 stars)
• microsoft/DeepSpeed (+410)

Top Research Topics
• cs.LG (machine learning)
• cs.CL (natural language processing)

Popular AI Tools
• transformers
• langchain

Important AI News
• OpenAI releases new multimodal model
• Google announces Gemini update
```

---

# Project Structure

```
ai-tech-radar

collectors/
    arxiv.py
    news.py
    github_repos.py
    github_trending.py

ranking/
    repos.py
    papers.py
    tools.py
    trends.py

prediction/
    repos.py
    trends.py

ai/
    digest.py
    summarizer.py

dashboard/
    app.py

storage/
    db.py
    schema.sql
    init_db.py
    ingest_arxiv.py
    ingest_news.py
    ingest_repos.py
    generate_digest.py

delivery/
    telegram.py

data/
    digests/

main.py
README.md
```

---

## Tech Stack

* **Language & Package Manager:** Python 3.14, `uv`
* **Database:** PostgreSQL, SQLAlchemy, `psycopg2-binary`
* **AI & Analytics:** Google Gemini (`google-genai`), `scikit-learn`
* **Dashboard:** Streamlit, Plotly
* **Data & Delivery:** `requests`, `feedparser`, `python-telegram-bot`
* **Automation:** GitHub Actions

---

## Setup

### Clone Repository

```bash
git clone https://github.com/raagul-vc/ai-tech-radar.git
cd ai-tech-radar
```

---

### Create Environment

Using **uv**:

```
uv venv
source .venv/bin/activate
uv sync
```

---

### Configure Environment Variables

Create a `.env` file:

```
GEMINI_API_KEY=your_key
TELEGRAM_TOKEN=your_token
CHAT_ID=your_chat_id
DATABASE_URL=postgresql://localhost/ai_radar
```

---

### Initialize Database

```
uv run python -m storage.init_db
```

---

# Running the System

Run the full pipeline:

```
uv run python main.py
```

Pipeline steps:

1. Collect research papers
2. Collect AI news
3. Collect GitHub repositories
4. Store data in PostgreSQL
5. Analyze trends
6. Generate intelligence digest
7. Send Telegram notification

---

# Automation

The system runs automatically using **GitHub Actions**.

Scheduled runs:

* **8:00 AM IST**
* **6:00 PM IST**

This ensures the AI intelligence report stays up to date.

---

# Future Improvements

Planned enhancements:

* AI-powered summarization
* Trend scoring algorithms
* Visualization dashboard
* Weekly AI trend reports
* Startup and funding tracking

---

# Why This Project Matters

AI Tech Radar demonstrates how to build a **modern data intelligence pipeline** combining:

* data engineering
* analytics
* automation
* AI summarization

It showcases practical skills used in:

* data platforms
* AI infrastructure
* research monitoring systems
* technology intelligence tools

---

# License

MIT License
