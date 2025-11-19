# 🌐 **AI News Aggregator**

*A smart news aggregation pipeline that fetches articles from multiple sources, extracts content, summarizes using AI models, and stores them for easy use.*

---

## 📖 **Overview**

AI News Aggregator is a Python-based system that:

* Collects news from **RSS feeds, websites, and YouTube transcripts**
* Extracts key text content using **BeautifulSoup**, **Docling**, and feed parsers
* Summarizes long-form content using **Large Language Models (OpenAI API)**
* Stores processed content in a **PostgreSQL database**
* Can be extended into dashboards, newsletters, apps, or research tools

This is a great starting project to explore **web scraping, AI summarization, automation, and data engineering** concepts.

---

## 🚀 **Features**

* 🔗 **Multi-source ingestion** (RSS, HTML pages, YouTube videos)
* 🧠 **AI-powered summarization** (OpenAI API)
* 📥 **Text extraction** using Docling + BeautifulSoup
* 🗃️ **Database storage** via SQLAlchemy (PostgreSQL)
* ⚙️ **Fully modular architecture** for easy extension
* 🛠️ **Environment-based configuration** using `python-dotenv`
* 📦 Built with modern Python (`pyproject.toml`)

---

## 🧰 **Tech Stack**

**Languages & Runtime**

* Python 3.12+

**Libraries**

* `requests`
* `beautifulsoup4`
* `feedparser`
* `markdownify`
* `docling`
* `pydantic`
* `sqlalchemy`
* `python-dotenv`
* `openai`

**Database**

* PostgreSQL

---

# 📂 **Project Structure**

```
ai-news-aggregator/
│── src/
│   ├── ingestion/        # Fetching articles, RSS feeds, videos
│   ├── extraction/       # Extracting readable text
│   ├── summarization/    # AI-powered summarizer
│   ├── database/         # SQLAlchemy models + DB utilities
│   └── utils/            # Helper functions
│
│── main.py               # Entry point
│── pyproject.toml        # Dependencies
│── .env                  # API keys (ignored in git)
│── README.md
```

---

# ⚙️ **Setup & Installation**

## 1️⃣ **Clone the Repository**

```bash
git clone https://github.com/divya-praksh/ai-news-aggregator.git
cd ai-news-aggregator
```

---

## 2️⃣ **Create a Virtual Environment**

### Windows

```bash
python -m venv venv
.\venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ **Install Dependencies**

Using the project’s `pyproject.toml`:

```bash
pip install .
```

OR if a `requirements.txt` exists:

```bash
pip install -r requirements.txt
```

---

## 4️⃣ **Environment Variables**

Create a `.env` file in the project root:

```
OPENAI_API_KEY=your_api_key_here
DATABASE_URL=postgresql://username:password@localhost:5432/ai_news
```

> 🔐 **Never commit your `.env` file**.

---

## 5️⃣ **Database Setup**

Make sure PostgreSQL is running.

If the project contains SQLAlchemy models, create tables:

```bash
python scripts/init_db.py
```

or whichever script initializes the DB.

---

# ▶️ **Running the Project**

Start the aggregator:

```bash
python main.py
```

This will:

1. Fetch new articles from sources
2. Extract & clean content
3. Generate summaries
4. Save results into the database
5. Print logs to the console

---

# 📈 **How It Works (High-Level Pipeline)**

### **1. Ingestion**

* RSS feeds → parsed via `feedparser`
* Web pages → fetched with `requests`
* YouTube videos → transcript via API

### **2. Extraction**

* HTML → cleaned using BeautifulSoup / Docling

### **3. Summarization**

* Long text passed to OpenAI
* Short, human-friendly summary returned

### **4. Storage**

* SQLAlchemy models store:

  * Title
  * URL
  * Source
  * Extracted text
  * AI summary
  * Published date

---

# 🛠️ **Customization**

You can easily extend:

* Add more news sources
* Replace OpenAI with any LLM
* Generate daily newsletter PDFs
* Build a Streamlit or React dashboard
* Convert to a cron job scheduler

---

# 🤝 **Contributing**

1. Fork the repository
2. Create a new feature branch
3. Commit with clear messages
4. Push and submit a Pull Request

---

# 📄 **License**

This project follows the license provided in the original source repository.

---
