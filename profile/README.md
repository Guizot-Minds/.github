# Guizot Minds

Welcome to **Guizot Minds** — a home for our AI assistants, automation pipelines, browser extensions, and financial/data tools maintained by our core team.

## 🚀 What we do
Guizot Minds designs, builds, and maintains practical AI, automation, and productivity tools powered by **Python**, **OpenAI-compatible LLMs**, **Telegram Bots**, and **Chrome Extensions**. From personal finance and IDX market assistants to automated content pipelines, news digests, and in-browser AI workflows, our goal is to build reliable, modular, and lightweight intelligent systems.

---

## 📂 Our AI & Automation Projects

Here are the active repositories developed by **Guizot Minds**:

### 🤖 AI Assistants (Telegram)

| Project | Source Code | Description | Tech Stack |
|---------|-------------|-------------|------------|
| **Guizot CV Assistant** | **[GitHub](https://github.com/Guizot-Minds/guizot-cv-assistant)** | Public AI-powered Telegram CV assistant that answers recruiter and client questions strictly from CV content with non-blocking LLM calls and per-user rate limiting. | Python, python-telegram-bot, OpenAI SDK, pytest |
| **Guizot Budget Assistant** | **[GitHub](https://github.com/Guizot-Minds/guizot-budget-assistant)** | Personal AI financial advisor & bookkeeper bot featuring hierarchical wallet/pocket accounting, OpenAI tool calling, receipt/transfer Vision OCR with confirmation flow, and PostgreSQL persistence. | Python, python-telegram-bot, OpenAI SDK, PostgreSQL (psycopg2), pytest |
| **Guizot Trade Assistant** | **[GitHub](https://github.com/Guizot-Minds/guizot-trade-assistant)** | Unified Indonesia Stock Exchange (IDX / `.JK`) technical analyzer and multi-strategy sector screener (interactive Telegram bot + CLI) with TTL-cached market data and on-demand AI insights. | Python, python-telegram-bot, yfinance, pandas, NumPy, OpenAI SDK, pytest |

### ⚡ Automation Pipelines

| Project | Source Code | Description | Tech Stack |
|---------|-------------|-------------|------------|
| **Glabs Content Builder** | **[GitHub](https://github.com/Guizot-Minds/glabs-content-builder)** | Modular AI content generation pipeline (Scraper → LLM → Canvas renderer) that automatically creates and schedules Instagram posts with Telegram bot control. | Python, OpenAI SDK, Pillow, BeautifulSoup, APScheduler, python-telegram-bot |
| **Glabs News Digest** | **[GitHub](https://github.com/Guizot-Minds/glabs-news-digest)** | Automated tech news aggregator that fetches 24-hour RSS feeds, summarizes top stories via LLM, and publishes digests to Telegram. | Python, feedparser, OpenAI SDK, Requests |

### 🧩 Browser Extensions

| Project | Source Code | Description | Tech Stack |
|---------|-------------|-------------|------------|
| **Zinc AI Extension** | **[GitHub](https://github.com/Guizot-Minds/zinc-ai-extension)** | Minimalist Chrome/Brave Manifest V3 Side Panel AI assistant with active-tab context, OpenAI-compatible/9router streaming, optional Agent Mode, and sandboxed HTML infographic viewer. | JavaScript, Chrome Extensions (MV3), OpenAI-compatible API |

---

## 🛠️ Core Tech Stack & Standards

All projects under **Guizot Minds** follow clean, standardized engineering practices:
- **Languages & Runtimes**: [Python](https://www.python.org/) (with modular `core/` blueprints and `pytest` coverage) & JavaScript (Chrome Manifest V3)
- **AI Integrations**: OpenAI-compatible LLM APIs (text, streaming, tool calling, and vision with explicit timeouts & retries)
- **Bots & Deployments**: [python-telegram-bot](https://python-telegram-bot.org/) with concurrent updates, plain-text normalization, and multi-platform webhook/polling support (Render & Railway)
- **Data & Persistence**: PostgreSQL with threaded connection pooling and row-level locking for relational state, plus lightweight TTL caching for market data
- **Configuration & Security**: Unified `.env` configuration (`python-dotenv`), fail-closed access control for private bots, optional webhook secret verification, and secrets strictly excluded from version control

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
