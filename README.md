# AI Learning & Projects

This repo tracks my hands-on learning path toward becoming an AI/ML engineer — real projects, not just tutorials.

## Projects

### 1. Titanic Survival Analysis
Exploratory data analysis of the Titanic passenger dataset using Python, Pandas, and Matplotlib.

**What I did:**
- Loaded and inspected a real-world dataset (891 passengers, 12 features)
- Handled missing data (177 missing Age values, filled using mean imputation)
- Explored survival patterns using filtering and grouped aggregations
- Visualized key findings with bar charts

**Key findings:**
- 63% of 1st class passengers survived, vs. only 24% of 3rd class passengers
- 74% of female passengers survived, vs. only 19% of male passengers

**File:** `first_notebook.ipynb`

**Tools:** Python, Pandas, Matplotlib, Jupyter

---

### 2. AI Instagram Caption Generator
A reusable AI tool that generates ready-to-post Instagram captions for small businesses, tailored by business type, product, and tone.

**What I did:**
- Integrated Google's Gemini API for text generation
- Applied prompt engineering techniques: role/task/context/format prompting and few-shot examples
- Built a reusable Python function that generates on-brand, audience-specific captions in seconds
- Designed with real freelance/client use in mind (tested across multiple business types: bakery, tuition center)

**Example output:** 3 tailored, hashtag-ready captions generated instantly for any business type and tone, with zero manual writing.

**File:** `llm_practice.ipynb`

**Tools:** Python, Google Gemini API, python-dotenv

**Note:** API keys are stored in a local `.env` file (excluded via `.gitignore`) and are never committed to this repo.

---

## About This Repo

I'm a full-stack web developer transitioning into AI engineering, building real, usable projects alongside structured learning. More projects will be added as I progress through data analysis, LLM applications, and AI agent development.
