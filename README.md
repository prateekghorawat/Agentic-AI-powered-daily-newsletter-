# Daily Brief — Automated Newsletter Generator

This project automatically generates a daily newsletter by scraping live news from the web, summarizing it using an LLM, creating charts from extracted data, and producing a formatted HTML output — all triggered from a simple Gradio UI.

---

## What it does

1. Opens a real browser using Playwright and visits news websites for each topic you specify
2. Extracts and cleans the raw text from those pages
3. Uses GPT-4o-mini to pull out the key stories and any numeric data mentioned
4. Writes a short, structured newsletter draft with 2-3 sections
5. Generates bar/line charts from the numbers found in the articles
6. Assembles everything into a professional HTML layout
7. Runs an evaluation loop — if the draft is not good enough, it regenerates it (up to 3 times)
8. Saves the final newsletter as a standalone HTML file and previews it in the UI

---

## Why LangGraph

The pipeline has multiple steps that depend on each other, and some steps need to loop back based on conditions. For example, after the evaluator checks the draft, it either approves it or sends it back to the writer to try again.

Managing this kind of flow with plain Python gets messy fast — you end up with nested if/else blocks and manual state passing everywhere.

LangGraph solves this by letting you define each step as a node and connect them with edges. Conditional edges handle branching logic — like "go to chart planning if visuals are needed, otherwise skip straight to layout." The state is a typed dictionary that flows through every node automatically, so each function just reads what it needs and writes back what it changed.

This makes the pipeline easy to read, easy to debug, and easy to extend with new steps.

---

## Pipeline structure

```
fetch_daily_news
      ↓
normalize_updates
      ↓
generate_newsletter_draft
      ↓
   [conditional]
   ├── needsvisuals=True  → plancharts → rendercharts → layout_newsletter
   └── needsvisuals=False →                             layout_newsletter
                                                               ↓
                                                  evaluate_newsletter_draft
                                                               ↓
                                                         [conditional]
                                                   ├── good enough → END
                                                   └── not good   → generate_newsletter_draft (loop)
```

---

## Tech stack

| Tool | What it does here |
|---|---|
| LangGraph | Orchestrates the multi-step pipeline with state management and conditional routing |
| LangChain | Wraps the LLM calls and Playwright browser tools |
| Playwright | Headless browser that visits real news websites and extracts text |
| GPT-4o-mini | Summarizes news, writes draft sections, plans charts, evaluates output |
| Pydantic | Defines the structured output schema for the evaluator |
| Matplotlib | Renders bar and line charts from extracted numeric data |
| Gradio | Provides the UI — input fields, preview tab, download button |
| python-dotenv | Loads the OpenAI API key from a `.env` file |
| nest_asyncio | Allows async code to run inside Jupyter notebooks |

---

## Setup

**1. Clone the repo**
```bash
gh repo clone prateekghorawat/Agentic-AI-powered-daily-newsletter-
cd daily-brief
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Install Playwright browser**
```bash
playwright install chromium
```

**4. Add your OpenAI API key**

Create a `.env` file in the root folder:
```
OPENAI_API_KEY=your_key_here
```

---

## How to run

Open `Newsletter.ipynb` in Jupyter and run all cells. The last cell launches a Gradio interface in your browser.

Fill in:
- **Period** — e.g. `Daily Briefing — Tuesday, June 16 2026`
- **Audience** — e.g. `General Professional`
- **Topics** — comma-separated, e.g. `ai, tech, business, finance`

Click **Generate Newsletter**. The pipeline runs end to end and the result appears in the Preview tab. You can also download the HTML file directly from the Download tab.

---

## Supported topics

| Topic | Source |
|---|---|
| ai | TechCrunch AI |
| tech | Hacker News |
| business | Reuters Business |
| finance | Reuters Markets |
| world | BBC World News |
| science | Science Daily |
| startups | TechCrunch Startups |

Any topic not in this list will fall back to a Google News search for that term.

---

## Project structure

```
daily-brief/
├── Newsletter.ipynb       # Main notebook
├── requirements.txt       # Python dependencies
├── .env                   # API keys (not committed)
├── .gitignore
├── README.md
└── charts/                # Generated chart images (created at runtime)
```

---

## Notes

- Charts are embedded directly into the HTML as base64, so the output file is fully self-contained and works without any local files
- The evaluator runs up to 3 loops — if the draft passes quality checks earlier, it stops
- Scraped text is capped at 4000 characters per topic to keep token usage reasonable
