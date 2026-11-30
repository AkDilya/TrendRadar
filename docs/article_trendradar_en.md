# TrendRadar: A Multi-Source Technology Trend Monitoring System with Local LLM-Assisted Analysis

## Abstract

Monitoring technology trends is complicated by the fragmentation of IT news sources and by the inability of generic feed readers to adapt to a reader's interests. This paper presents TrendRadar, a decision-support system that collects articles from Hacker News and Dev.to, enriches them with technology tags, sentiment labels and category labels, and stores them in MongoDB. A locally hosted language model (Ollama, Qwen 2.5 0.5B) generates short English summaries and supports a keyword-based fallback when the model is unavailable. A FastAPI backend exposes REST endpoints for analytics, an interactive technology graph, favourites, subscriptions and JWT-based personalisation via GitHub OAuth. A React frontend visualises trends, compares technologies and ranks a "For You" feed using a transparent weighted formula. The system is deployed as five Docker Compose services. A pilot run collected more than 170 articles; functional checks confirmed API availability, successful OAuth redirection and generation of English summaries. The main limitations are the small language model and a title-keyword filter that restricts coverage. Possible extensions include a Telegram notification bot and an expanded technology taxonomy.

**Keywords:** technology trends; online news monitoring; Hacker News; Dev.to; MongoDB; FastAPI; local LLM; Ollama; personalised feed.

The structure of this paper follows the template extracted from Elsevier articles (see [Article structure analysis](./article_structure_analysis.md)).

---

## 1. Introduction

IT professionals follow dozens of sources — Hacker News, Dev.to, vendor blogs, conference feeds. The amount of information exceeds what a person can read, while general-purpose aggregators provide neither technology-level analytics nor personalisation. Existing "trending" pages show only a ranked list of stories and lose the context: which technologies are discussed together, how the discussion tone changes, and which items are new since the user's last visit.

In this paper we describe **TrendRadar**, a system that turns raw IT news into structured analytics and a personalised feed. The main contributions are:

1. a multi-source collector with a unified storage schema and a hybrid (LLM + rules) enrichment pipeline;
2. an analytics API and a React interface with a technology graph, timeline, sentiment charts and a hidden-gems widget;
3. a personalisation layer (favourites, subscriptions, "For You" ranking) built on GitHub OAuth and JWT;
4. a reproducible Docker Compose deployment of the whole stack, including a local Ollama instance.

The remainder of the paper is organised as follows. Section 2 reviews related work and formulates the research questions. Section 3 describes the architecture and data model. Section 4 presents the collection, enrichment and ranking methods. Section 5 reports the experimental setup, Section 6 the results, Section 7 the discussion, and Section 8 concludes.

## 2. Literature review and research gaps

### 2.1. News monitoring systems

Automatic online news monitoring was studied long before the LLM era. The system described in [1] acquires online news, represents documents as feature vectors, selects features and classifies messages for syndromic surveillance; its structure — *data acquisition → representation → classification → experimental study* — is close to the pipeline of TrendRadar. Similar works use social-media messages for decision support [2] and measure how the timeliness and richness of information affect engagement [3].

### 2.2. Technology extraction and LLM-based summarisation

Survey work on computer-vision-based human analysis [4] demonstrates a typical structure for a systematic review: taxonomy → per-topic survey → datasets → open issues. Applied papers such as [5] and [6] follow the IMRaD pattern: related work → proposed method → experiments → conclusion. In our system the LLM is used only for two narrow tasks — short summarisation and technology extraction — while all deterministic logic (deduplication, filtering, ranking) remains in ordinary code. This follows a hybrid approach: a small local model is acceptable when the output is auxiliary rather than critical.

### 2.3. Research gaps

The reviewed systems usually solve one part of the problem: collection, classification or visualisation. We identified three gaps:

- **G1.** No unified pipeline from heterogeneous IT sources to a technology-level graph and a personalised feed.
- **G2.** Analytics systems rarely expose the ranking rule to the user; recommendations remain opaque.
- **G3.** Cloud LLM APIs create cost and privacy concerns; a fully local alternative is desirable for a student or demo deployment.

### 2.4. Research questions

- **RQ1.** Can a multi-source collector with a hybrid enrichment pipeline build a structured technology corpus with acceptable coverage?
- **RQ2.** Can a small local LLM produce readable English summaries for collected articles?
- **RQ3.** Can a transparent weighted ranking rule provide useful personalisation without an external recommender service?

## 3. System design and architecture

### 3.1. Architecture

The system consists of five Docker Compose services:

```mermaid
flowchart LR
  HN[Hacker News API] --> C[collector]
  DT[Dev.to API] --> C
  C --> O[Ollama: qwen2.5:0.5b]
  C --> M[(MongoDB: trendradar)]
  O -. summaries / tags .-> C
  M --> B[FastAPI backend :8000]
  B --> O
  B --> F[React SPA :5173 via nginx]
  GH[GitHub OAuth] --> B
```

The collector writes directly to MongoDB through the backend's `database.py` module; the backend never polls the collector. Ollama is reachable inside the Compose network at `http://ollama:11434` and has no published port. MongoDB is published on port 27017 for local tooling.

### 3.2. Data model

| Collection | Key | Main fields |
|---|---|---|
| `trend_events` | unique `id` | `title`, `url`, `source`, `score`, `descendants`, `created_at`, `technologies[]`, `sentiment`, `category` |
| `favorites` | `article_id`, `user_key` | `added_at` |
| `subscriptions` | `user_key`, `technology` | `created_at`, `last_seen_at` |
| `users` | `github_id` | `username`, `avatar_url`, registration date |

Indexes are created by the backend at startup. Technology names are canonical: a synonym map reduces variants (`js`, `next.js`, `claude`, `qwen`, etc.) to a fixed taxonomy.

### 3.3. API groups

`/api/trends` (summary, timeline, technologies, summarise), `/api/graph`, `/api/feed`, `/api/favorites`, `/api/subscriptions`, `/api/auth` (GitHub OAuth), `/api/stats` (public statistics) and `/api/admin` (protected statistics and maintenance). CORS is restricted to `http://localhost:5173`.

## 4. Proposed methods

### 4.1. Collection and filtering

The scheduler performs an initial load of up to 300 stories and then fetches 50 Hacker News stories every five minutes; Dev.to is queried for the last seven days, 50 articles per page. Articles are deduplicated by their source identifier. A title-keyword filter keeps only items that mention a known technology; a synonym dictionary maps modern names (`claude`, `gemini`, `codex`, `deepseek`, `qwen`, `svelte`, `clickhouse`, `terraform`, …) onto canonical categories.

### 4.2. Enrichment

When `USE_LLM = True`, Ollama extracts technologies, sentiment and category; otherwise a rule-based keyword and lexicon fallback is used. Summaries are generated with a short English prompt:

> *"You are an IT analyst. Write a brief summary (4–5 sentences) of this article in English. Title: {title}."*

The request uses temperature 0.4 and a 30-second timeout. If Ollama is unreachable, the endpoint returns the English fallback text "AI is temporarily unavailable" instead of failing.

### 4.3. Personalisation and ranking

Authentication uses GitHub OAuth; the backend issues an HS256 JWT valid for 30 days, signed with a mandatory `JWT_SECRET`. Favourites are stored per user; subscriptions are keyed by `(user_key, technology)` with `last_seen_at` used to compute the number of new articles.

The "For You" feed ranks the last 300 articles from a 30-day window with a transparent score:

```
score = 30 · I(subscribed technology)
      + 20 · I(published after subscription's last_seen_at)
      + 10 · I(technology appears in user's favourites)
      + 20 · recency(20 days, linear)
      + 0.01 · HN score
```

The weights are constants in `backend/routers/feed.py`, so the recommendation is reproducible and auditable. Admin endpoints require `X-Admin-Key`; if `ADMIN_KEY` is not configured they return 503 rather than falling back to a public default.

## 5. Experimental study

### 5.1. Environment

| Component | Version / value |
|---|---|
| Host | Windows 11, Docker Desktop with WSL2 |
| Database | MongoDB 7 in Docker, volume `trendradar_data` |
| Backend | Python 3.14, FastAPI, Motor, python-jose |
| Frontend | React 18, Vite, Tailwind CSS (CDN) |
| LLM | Ollama container, `qwen2.5:0.5b` |
| Deployments | 5 Docker Compose services |

### 5.2. Procedure and metrics

Four checks were performed:

1. **Coverage (RQ1):** the current Hacker News top-50 was passed through the keyword filter before and after extending the synonym dictionary; the share of matching stories was compared.
2. **Summarisation (RQ2):** `POST /api/trends/summarize` was called with several English titles; the response language and content were inspected manually.
3. **API availability:** `/api/health`, `/api/trends/summary` and `/api/graph` were requested; the GitHub endpoint was checked for the expected 307 redirect.
4. **Personalisation (RQ3):** `/api/feed` was called with a JWT; the absence of server errors and the structure of the response were verified.

## 6. Results

### 6.1. Functional verification

| Check | Result |
|---|---|
| `/api/health` | `{"status":"ok","database":"ok"}` |
| `/api/trends/summary` | 200, top technology: AI |
| `/api/graph` | 200, 10 technology nodes |
| `/api/auth/github` | 307 → GitHub authorize URL with correct callback |
| `/api/trends/summarize` | 200, English text from the local model |
| `/api/feed` | 200 after fixing a missing `timezone` import |

A pilot run collected 171 documents. The first pass stored 127 Hacker News and 29 Dev.to articles, and subsequent cycles added the remaining records.

### 6.2. Coverage of the keyword filter

Before extending the taxonomy, 23 of 50 top stories (46%) passed the filter. After adding modern AI/Web/Database/DevOps/Security/Hardware terms, 25 of 50 (50%) passed. The increase is modest, but it recovers precisely the articles that previously failed repeatedly — for example *"Qwen4-Max"* and *"Claude Code and Codex reverse engineered my 1994 Jeep's ECU"*.

### 6.3. Summarisation quality (RQ2)

For the title *"Docker Compose 2.30 adds wait conditions"* the model produced a coherent four-sentence English summary describing the release and the purpose of wait conditions. The output is grammatically correct, but some dates and version details are unreliable — a known limitation of a 0.5B parameter model.

### 6.4. Answers to the research questions

- **RQ1:** yes, but coverage is limited by title-keyword filtering; the corpus grows slowly as the Hacker News top list rotates.
- **RQ2:** yes for readability, no for factual precision; the fallback guarantees availability when Ollama is down.
- **RQ3:** yes — the weighted formula is simple, transparent and requires no external recommender.

## 7. Discussion

**Limitations.** (i) The 0.5B model hallucinates dates and facts; upgrading to Qwen 2.5 1.5B/3B is advisable for a user-facing product. (ii) Filtering only titles loses relevant articles whose technology appears in the body. (iii) MongoDB is published without authentication; the stack is intended for local use only. (iv) The frontend depends on a Tailwind CDN, so styling requires network access. (v) Results were obtained in a single pilot run, not in a long-term controlled experiment.

**Threats to validity.** The coverage measurement used one snapshot of the Hacker News top-50; the ranking formula was checked functionally rather than through a user study. Consequently, the numbers should be read as a feasibility demonstration, not as a benchmark.

**Comparison.** Unlike the news-classification system in [1], TrendRadar does not attempt disease surveillance; it targets technology trends and adds an interactive graph plus personalisation. Unlike general aggregators, it exposes the ranking rule and runs entirely on local infrastructure.

## 8. Conclusions and future directions

TrendRadar demonstrates that a student-scale stack (FastAPI + MongoDB + React + local Ollama) can provide multi-source collection, technology analytics and personalised news delivery. The implementation is reproducible with `docker compose up --build`, and all secrets are supplied through an untracked `.env` file.

Future work includes: (1) a Telegram bot for subscription notifications and daily AI digests; (2) an expanded taxonomy with body-text extraction; (3) a larger local model; (4) a long-term evaluation with user feedback; and (5) optional MongoDB authentication.

## Declarations

- **Competing interests:** no competing interests are declared.
- **Data availability:** the source code and documentation are available at `https://github.com/AkDilya/TrendRadar`. Collected data are stored locally in the `trendradar` MongoDB database.
- **Acknowledgements:** Hacker News and Dev.to public APIs; Ollama and the Qwen team.

## References

1. Zhang et al. *Automatic online news monitoring and classification for syndromic surveillance*. Decision Support Systems, DOI 10.1016/j.dss.2009.04.016.
2. Improved healthcare disaster decision-making utilizing information extraction from complementary social media data during the COVID-19 pandemic. Decision Support Systems, DOI 10.1016/j.dss.2023.113983.
3. Impact of information timeliness and richness on public engagement on social media during COVID-19 pandemic. Decision Support Systems, DOI 10.1016/j.dss.2022.113752.
4. Eyiokur et al. *A survey on computer vision based human analysis in the COVID-19 era*. Image and Vision Computing, 2023, DOI 10.1016/j.imavis.2022.104610.
5. Wu et al. *FMD-Yolo: An efficient face mask detection method for COVID-19 prevention and control in public*. Image and Vision Computing, 2022, DOI 10.1016/j.imavis.2021.104341.
6. Qayyum et al. *Progressive ShallowNet for large scale dynamic and spontaneous facial behaviour analysis in children*. Image and Vision Computing, 2022, DOI 10.1016/j.imavis.2022.104375.
7. Hacker News Firebase API — https://github.com/HackerNews/API ; DEV Community API — https://developers.forem.com/api .
8. Ollama documentation — https://docs.ollama.com .
