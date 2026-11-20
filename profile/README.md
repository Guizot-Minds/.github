# Guizot Minds

Welcome to **Guizot Minds** — a home for our Python-based AI assistants, MCP (Model Context Protocol) servers, automation pipelines, and financial/data tools maintained by our core team.

## 🚀 What we do
Guizot Minds designs, builds, and maintains practical AI, automation, and backend tooling powered by **Python**, **OpenAI-compatible LLMs**, **FastAPI**, **MCP**, and **Telegram Bot** integrations. From structured MCP servers and AI content generators to automated news digests and IDX stock analysis tools, our goal is to build reliable, modular, and lightweight intelligent systems.

---

## 📂 Our AI, MCP & Automation Projects

Here are the primary Python, AI, and MCP repositories developed by **Guizot Minds**:

| Project | Source Code | Description | Tech Stack |
|---------|-------------|-------------|------------|
| **Guizot CV MCP** | **[GitHub](https://github.com/Guizot-Minds/guizot-cv-mcp)** | Model Context Protocol (MCP) server that parses and serves structured CV/resume data with section-based search and retrieval tools. | Python, FastMCP, FastAPI, Uvicorn |
| **Guizot Budget MCP** | **[GitHub](https://github.com/Guizot-Minds/guizot-budget-mcp)** | Budget Tracker REST API and MCP server for managing expenses, date/category filters, and monthly summaries backed by PostgreSQL. | Python, FastAPI, fastapi-mcp, PostgreSQL, Pydantic |
| **Guizot CV AI Bot** | **[GitHub](https://github.com/Guizot-Minds/guizot-cv-ai-bot)** | AI-powered Telegram CV assistant that answers recruiter and client questions strictly from CV content using configurable OpenAI-compatible endpoints. | Python, python-telegram-bot, OpenAI SDK |
| **Glabs Content Builder** | **[GitHub](https://github.com/Guizot-Minds/glabs-content-builder)** | Modular AI content generation pipeline (Scraper → LLM → Canvas renderer) that automatically creates and schedules Instagram posts with Telegram bot control. | Python, OpenAI SDK, Pillow, BeautifulSoup, APScheduler, python-telegram-bot |
| **Glabs News Digest** | **[GitHub](https://github.com/Guizot-Minds/glabs-news-digest)** | Automated tech news aggregator that fetches 24-hour RSS feeds, summarizes top stories via LLM, and publishes digests to Telegram. | Python, feedparser, OpenAI SDK, Requests |
| **Glabs Stock Analyzer** | **[GitHub](https://github.com/Guizot-Minds/glabs-stock-analyzer)** | Telegram bot (`/analyze`) that fetches Indonesian (IDX) stock data from Yahoo Finance, computes technical indicators, and returns beginner-friendly analysis. | Python, python-telegram-bot, yfinance, pandas |
| **Glabs Stock Screener** | **[GitHub](https://github.com/Guizot-Minds/glabs-stock-screener)** | Automated screener for Indonesia Stock Exchange (IDX) stocks using technical and liquidity rules (MA20, 20-day average volume, and price filters). | Python, yfinance, pandas, NumPy |

---

## 🛠️ Core Tech Stack & Standards

All projects under **Guizot Minds** follow clean, modular Python engineering practices:
- **Language & Runtime**: [Python](https://www.python.org/)
- **AI & Protocols**: OpenAI-compatible LLM APIs & [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) (`FastMCP`, `fastapi-mcp`)
- **APIs & Bots**: [FastAPI](https://fastapi.tiangolo.com/), [python-telegram-bot](https://python-telegram-bot.org/), and webhook/polling deployments
- **Configuration & Security**: Environment-driven configuration via `.env` (`python-dotenv`) with secrets excluded from version control

---

## ⚠️ Contribution & Feedback Policy

At this moment, Guizot Minds repositories are **not open for external code contributions**.
- We are not accepting pull requests or external code contributions.
- These repositories and tools are maintained internally, and feature development is managed solely by our core team.
- If you fork these projects for personal learning or self-use, you’re free to do so — but please understand they are not part of our official release or support pipeline.

If you have feedback, bug reports, or feature suggestions, feel free to open an issue or reach out via our discussions.

---

## ❤️ License & Acknowledgements

All our public projects are shared for transparency, learning, and portfolio reference. Please refer to each repository’s `LICENSE` file for specific licensing details.

Thanks for visiting Guizot Minds 👋
