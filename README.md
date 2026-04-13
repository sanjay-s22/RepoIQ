# RepoIQ

Analyze any public GitHub repository using AI. Point it at a repo, get back a structured breakdown of the tech stack, architecture, code quality scores, and potential risk areas — all as JSON. 
It is designed to help developers quickly understand unfamiliar codebases, identify potential issues, and accelerate onboarding.

Built with FastAPI and Groq (LLaMA-3). Results are cached in SQLite so re-analyzing the same repo is instant.

---

## What it does

- Fetches the full file tree of any public GitHub repo
- Filters out noise (node_modules, lock files, build output, etc.)
- Picks the top 20 most relevant files by size
- Chunks the code with overlap and sends it to Groq in batches
- Synthesizes everything into one structured JSON result
- Generates a README if the repo doesn't have one
- Caches results so the same repo isn't analyzed twice

---

## Stack

- **FastAPI** — REST API with background job processing
- **Groq** (LLaMA-3.3-70B) — code analysis and synthesis
- **SQLAlchemy** + SQLite — job storage and result caching
- **httpx** — async GitHub API and Groq API calls

---

## Setup

```bash
git clone https://github.com/sanjay-s22/RepoIQ
cd repoiq

# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup environment variables
copy .env.example .env
# Open .env and add your keys:
# GROQ_API_KEY=your_key_here
# GITHUB_TOKEN=your_token_here
```

**Get your keys:**
- Groq API key → [console.groq.com](https://console.groq.com/keys)
- GitHub token → Settings → Developer Settings → Personal access tokens (no scopes needed)

```bash
uvicorn main:app --reload
```

Open `http://localhost:8000/docs` to use the Swagger UI.

---

## API

### `POST /analyze`
Submit a repo for analysis. Returns a job ID immediately.

```json
{ "repo_url": "https://github.com/owner/repo" }
```

```json
{
  "job_id": "4f344140-39dd-4836-...",
  "status": "pending",
  "message": "Poll GET /analysis/{job_id} for results."
}
```

### `GET /analysis/{job_id}`
Poll for results. Returns status while running, full JSON when done.

### `GET /history`
List all previously analyzed repos with metadata.

---

## Sample Output (example analysis of a repository)

Full sample output is available in `sample_output.json`.

```json
{
  "tech_stack": {
    "languages": ["C", "Python", "MATLAB"],
    "frameworks": ["Vitis", "Xilinx Vivado", "OpenCV"]
  },
  "architecture_pattern": "Embedded Systems",
  "code_quality": {
    "overall_score": 80,
    "summary": "Well-organized code with good documentation, but improvements needed in error handling and complexity."
  },
  "risk_areas": [
    {
      "file": "Vitis/SW_Implementation_ARM.c",
      "issue": "Potential buffer overflow",
      "severity": "high"
    },
    {
      "file": "Vitis/SW_Implementation_ARM.c",
      "issue": "Potential memory leaks",
      "severity": "medium"
    }
  ],
  "summary": "FPGA-based image haze removal system using C and Vitis, with good structure but some performance and safety risks."
}
```

---

## Project structure

```
RepoIQ/
├── .gitignore          # Git ignore rules
├── README.md           # Project documentation
├── analyzer.py         # Groq LLM calls: analysis + synthesis
├── chunker.py          # Code chunking with overlap + batching
├── config.py           # Environment variable handling
├── database.py         # SQLAlchemy models + SQLite storage
├── fetcher.py          # GitHub API: fetch repo tree + file contents
├── main.py             # FastAPI app and API endpoints
├── requirements.txt    
└── sample_output.json  # Full example analysis output

```

---

## Notes

- Free Groq tier has rate limits — the analyzer adds delays between batches automatically
- Analysis takes 1-3 minutes depending on repo size
- Only public repos are supported
- GitHub token is optional but recommended (raises rate limit from 60 to 5000 req/hr)
