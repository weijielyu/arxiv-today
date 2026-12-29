# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

A **Claude-powered daily arXiv digest** (cs.CV by default). Each run fetches the day's announced papers, **scores every one** against the researcher's interests, writes deep structured summaries for the high-scoring papers, saves a markdown report, and pushes the top picks to Slack. Methodology is ported from [HarborYuan/paper_agent](https://github.com/HarborYuan/paper_agent).

## Two execution paths

This repo supports the same methodology two ways:

1. **Scheduled routine (PRIMARY, no API key)** — a Claude Code routine runs daily on the user's **Max subscription**. The agent does the scoring and summarization *itself, in-session* — no Anthropic API key, no per-token cost. This is the engine that actually produces everything in `reports/`. See "Routine methodology" below.
2. **Python pipeline (reference, needs API key)** — `src/` is a standalone backend that does the same thing via the **Anthropic Claude API**. It requires a paid `ANTHROPIC_API_KEY` from console.anthropic.com (separate from a Claude.ai subscription), so it's kept as a clean reference / for anyone with API access — not the default runner.

**No keyword filtering.** Both paths score *every* announced paper against the profile rather than pre-filtering by keyword — this is deliberate (keyword gates were missing relevant papers). Relevance comes entirely from the LLM's judgment against the profile.

---

## Researcher Profile

**Weijie Lyu** — EECS PhD at UC Merced (advisor: Prof. Ming-Hsuan Yang), Research Scientist Intern at Apple (advisor: Dr. Lu Jiang).

**Interests, in priority order** (drives the scoring rubric): (1) **agentic AI research & automated scientific discovery** (AI scientist systems, autonomous research agents, LLM-driven experiment loops, multi-agent research pipelines), (2) **video generation**, (3) **image generation**, (4) **3D reconstruction & generation**, (5) **human video & face**. Close collaborators (boosted in scoring): Ming-Hsuan Yang, Zhixin Shu, Xiangtai Li, Yujing Wang, Xueting Li, Yi-Hsuan Tsai, Lu Jiang. Explicit avoid-list (score low, flag `domain_mismatch`): medical imaging, remote sensing, autonomous driving (unless 3D-relevant), action recognition, NLP benchmarks, agricultural/satellite tasks.

The canonical, machine-read copy of this profile lives in `USER_PROFILE` in [src/config.py](src/config.py) — edit it there; this section is the human summary. Note that `SCORING_SYSTEM` in [src/prompts.py](src/prompts.py) also hardcodes a priority ordering in its `relevance = 5` anchor ("video generation first…"), which predates agentic AI becoming priority 1 — update both when priorities change.

---

## Commands

Requires [uv](https://docs.astral.sh/uv/). Python ≥ 3.11.

```bash
uv sync                       # install dependencies
cp .env.example .env          # then fill in ANTHROPIC_API_KEY (+ Slack webhooks)
uv run python -m src          # run the full daily pipeline (fetch → score → summarize → report → Slack)
```

**`.env` gotcha:** the hand-rolled loader in [src/config.py](src/config.py) does not strip inline comments, but `.env.example` has them on the `ARXIV_SCORE_THRESHOLD` / `ARXIV_TOP_PICK_MIN` / `ARXIV_MAX_TOP_PICKS` lines. A verbatim copy makes every import of `src.config` fail with `ValueError: invalid literal for int()` — delete those trailing comments from `.env`.

The cloud routine pushes to `main` directly, so a local clone is often behind: `git pull` before reading or editing `reports/`.

There is **no test suite and no linter config** in this repo (`pytest` is in the dev group but `tests/` does not exist). Verify changes by exercising a single stage directly — each module is importable standalone and only `llm.py` needs an API key:

```bash
# Fetch only — no API key needed, checks the listing scraper against today's arXiv
uv run python -c "from src import arxiv_client; ps=arxiv_client.fetch_today('cs.CV'); print(len(ps), ps[0].title)"

# Full-text extraction for one paper (HTML → PDF → abstract fallback chain)
uv run python -c "from src.models import Paper; from src.pdf_service import fetch_full_text; print(fetch_full_text(Paper(id='2608.04436', title='', abstract=''))[:500])"

# Report rendering without any network calls
uv run python -c "from src import report; print(report.build_report('2026-01-01', 0, [], []))"
```

After a run, sync reports so other machines stay current:
```bash
git add reports/ && git commit -m "daily: $(date +%Y-%m-%d)" && git push
```

`.mcp.json` registers the `arxiv-mcp-server` MCP server (search/download/read papers), enabled in `.claude/settings.local.json`. Its tools are an alternative to hand-rolled fetching when working interactively.

---

## Architecture

```
src/
├── config.py        ← settings (model, categories, thresholds, Slack webhooks) + USER_PROFILE + .env loader
├── models.py        ← Paper dataclass (carries scores + summary through the pipeline)
├── arxiv_client.py  ← fetch announced IDs from the recent listing, metadata via arXiv Atom API
├── pdf_service.py   ← full-text extraction (arXiv HTML → PDF → abstract fallback)
├── prompts.py       ← scoring rubric + summarization prompt + JSON score schema
├── llm.py           ← Claude scoring (structured outputs) + summarization, async + bounded
├── notifier.py      ← Slack digest (substantive: score + authors + TL;DR + contributions + report link)
├── report.py        ← writes reports/daily/YYYY-MM-DD.md
└── pipeline.py      ← orchestration: fetch → score → summarize top picks → report + notify
reports/daily/       ← generated markdown archive (git-synced, one file per announcement day)
reports/categories/  ← running per-topic logs; only auto_research.md is still maintained
projects/agent/      ← the user's own research proposal (not pipeline output; the PDFs auto_research.md links here are not in git)
```

`Paper` ([src/models.py](src/models.py)) is the single object threaded through every stage — fetch fills metadata, scoring fills `score`/`relevance`/`novelty`/`clarity`/`risk_flags`/`reason` in place, summarization fills `summary` in place. Stages mutate rather than return new objects, so ordering in [src/pipeline.py](src/pipeline.py) matters.

**Pipeline stages** ([src/pipeline.py](src/pipeline.py)):
1. **Fetch** — all arXiv IDs in the most recent day-section of `arxiv.org/list/<cat>/recent` (new submissions **plus** cross-lists; `show=2000` so a busy day isn't truncated), metadata from the arXiv Atom API in batches of 100. The day-section is isolated by slicing between the first two `<h3>` headers; cross-lists are interleaved inline, so cutting at the first cross-list would truncate the day — do not "fix" this. `ARXIV_MAX` / the `n` argument is vestigial and no longer caps anything.
2. **Score** — every paper scored 0–100 by Claude with structured outputs, concurrently (bounded by `ARXIV_CONCURRENCY`). The score is **holistic** (a precise integer 0–100), informed by relevance/novelty/clarity sub-signals plus collaborator/notable boosts, a **+10 bonus when the paper has a project webpage** (URL / GitHub repo / demo cited in the abstract), and risk-flag penalties — deliberately *not* a rigid `10r+5n+5c` formula, which would snap every score to a multiple of 5 (see `SCORING_SYSTEM` in [src/prompts.py](src/prompts.py)). A failed scoring call sets `score = 0` rather than raising, so one bad paper can't sink a run.
3. **Filter/rank** — keep ≥ `ARXIV_SCORE_THRESHOLD` (50); top picks = ≥ `ARXIV_TOP_PICK_MIN` (80), capped at `ARXIV_MAX_TOP_PICKS` (**0 = no cap**, quality-driven count).
4. **Summarize top picks** — fetch full text and write a structured briefing (TL;DR / Problem / Key Contributions / Method / Why It Matters).
5. **Report + notify** — write the daily markdown report and post top picks to Slack. `notifier.py` re-parses the `##` sections out of the generated summary markdown, so the summary headings in `SUMMARY_SYSTEM` and the extraction in `extract_tldr` / `extract_contributions` must stay in sync.

Key environment variables (see [.env.example](.env.example)): `ANTHROPIC_API_KEY` (required for the Python path only), `ARXIV_MODEL` (default `claude-sonnet-4-6`), `ARXIV_CATEGORIES`, `ARXIV_SCORE_THRESHOLD`, `ARXIV_TOP_PICK_MIN`, `ARXIV_MAX_TOP_PICKS`, `ARXIV_CONCURRENCY`, `SLACK_WEBHOOK_URL`, `SLACK_WEBHOOK_URL_2`.

---

## Claude API conventions (for anyone editing src/llm.py)

- Use the official **Anthropic Python SDK** (`anthropic`), never an OpenAI-compatible shim.
- Default model is **`claude-sonnet-4-6`** for both scoring and summarization (`ARXIV_MODEL`). Do not silently change models.
- **Scoring** uses structured outputs (`output_config={"format": {"type": "json_schema", "schema": SCORE_SCHEMA}}`) — keep the schema within the supported subset (no numeric min/max; `additionalProperties: false`).
- **Prompt caching:** the scoring rubric + profile is a stable system-prompt prefix with a `cache_control` breakpoint — keep volatile per-paper content in the user message so the prefix stays cacheable.
- Scoring/summarization run concurrently via `AsyncAnthropic` bounded by a semaphore; the SDK auto-retries 429/5xx. The client is constructed lazily so importing `llm` never requires a key.

---

## Routine methodology (the path that actually runs)

The daily routine is a Claude Code cloud session on the user's Max subscription (model: Sonnet 5.6, `claude-sonnet-5-6` — faster/lighter than Opus for scoring the full day's list in one session). Its prompt instructs the agent to, in one session:

1. **Fetch** all papers announced today from the recent listing's first day-section (new submissions **plus** cross-lists, `show=2000`) for **cs.CV**; pull title/abstract/authors via the arXiv API.
2. **Score every paper** with a holistic integer 0–100 against the profile (relevance/novelty/clarity as signals, plus collaborator/notable boosts and risk-flag penalties — a precise score like 87 or 93, not a multiple-of-5 formula). **No keyword filtering.**
3. **Summarize by quality, not a fixed count** — every paper scoring **≥ 80** gets a full-text structured summary (fetch `arxiv.org/html/<id>`; TL;DR / Problem / Key Contributions / Method / Why It Matters — *no Results section: "better than baselines" claims aren't useful*). Some days that's 3 papers, some days 15.
4. **Write** `reports/daily/YYYY-MM-DD.md` (see "Report formats" below). Append any auto_research papers scoring ≥ 70 to `reports/categories/auto_research.md`. Then `git add reports/ && commit -m "daily: YYYY-MM-DD" && push`.
5. **Notify Slack** — post the ≥80 picks (each: score + title link + authors + TL;DR + 2–3 Key Contributions bullets) plus a link to the full report, to `SLACK_WEBHOOK_URL` / `SLACK_WEBHOOK_URL_2` (read from the environment; treat as secret).

The routine needs **no `ANTHROPIC_API_KEY`** (the agent is Claude, on the subscription); it only needs the Slack webhook env vars set in the cloud environment, and GitHub access for clone/push.

---

## Report formats

The routine writes these by hand, so the format varies between days: H1 wording and top-pick headings (`### [id] Title`, `### 1. Title`, `### Score: …`) both differ. **Use the template below** for new reports rather than copying the latest file or `report.py`'s output (which emits "Daily Report" / "⭐ Top Picks"). Anything that parses existing reports must tolerate the variants; the `## TL;DR`-style section headings and `Score 50–79` table are the steadier landmarks.

`reports/daily/YYYY-MM-DD.md`:

```markdown
# arXiv cs.CV Daily Digest — 2026-08-06

**Total papers announced today:** 131 (new submissions + cross-lists)

---

## Top Picks (Score ≥ 80)

---

### [2608.04436] Paper Title

**Score: 83/100** · [arXiv:2608.04436](https://arxiv.org/abs/2608.04436) · [Project Page](https://...)

**Authors:** ...

## TL;DR / ## Problem / ## Key Contributions / ## Method / ## Why It Matters

---

## Other Relevant Papers (Score 50–79)

| Score | Paper | arXiv | Why |
```

Reports dated 2026-05-22 and 2026-05-25 use a legacy hand-curated format; ignore them as templates.

`reports/categories/` holds five running per-topic logs, but only **auto_research.md** is still updated — the other four (`video_generation`, `image_generation`, `3d_reconstruction`, `human_reconstruction`) stopped at 2026-05-26 and are historical. New days are appended at the end of the file. Entries under a `## YYYY-MM-DD` header look like:

```markdown
### 2608.04436 — Paper Title
**Authors:** ...
**Score:** 83/100

2–3 sentence summary.

---
```

---

## Known doc drift

[README.md](README.md) predates several changes and is **not** authoritative: it says cross-lists are excluded (they are included), gives `ARXIV_TOP_PICK_MIN=70` / `ARXIV_MAX_TOP_PICKS=5` (actually 80 / 0), describes scoring as `relevance·10 + novelty·5 + clarity·5` (now holistic), and lists a Results section in the summary structure (removed). The module docstring at the top of [src/arxiv_client.py](src/arxiv_client.py) carries the same stale cross-list claim, contradicted by the accurate docstring on `fetch_new_submission_ids`. Trust `src/config.py`, `src/prompts.py`, and this file.
