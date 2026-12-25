# Architecture

This is a plan, not a spec. Nothing here is built yet, and any of it can change.

Constraints: two people, one month, free tiers only.

## Components

- **Frontend** (Next.js): the dashboard.
- **Backend** (FastAPI): serves results and starts the worker.
- **Worker** (Python): a separate process that does the crawling and labeling.
- **Database** (Postgres): one local, one deployed, with the same schema.

## Local and deployed mode

- **Local** (`LOCAL_MODE=true`): can start runs. The LLM key lives only in `.env`.
- **Deployed** (`LOCAL_MODE=false`): read-only, and shows published runs only.

## Run flow

1. **Crawl:** find videos for the topic and collect their comments.
2. **Relevance:** the LLM filters out off-topic comments.
3. **Stance:** the LLM labels each remaining comment support, neutral or oppose, using the
   video's title and description as context.
4. **Evaluate:** compare the labels with the hand-labeled gold set.
5. **Publish:** copy the finished run to the deployed database.

Each batch is saved as it finishes, so an interrupted run can resume. Only one run is active
at a time.

## Decisions to make

Fill in the decision under each one.

### 1. How do we crawl YouTube?

- **Scrapers** (yt-dlp and youtube-comment-downloader): no API key, but they can break without
  warning and may conflict with YouTube's terms.
- **Official Data API:** more stable, with a free daily quota, but needs a key and limits how
  long data can be stored.

Suggestion: put either one behind a small interface so we can swap it later.

Decision:

### 2. One stance target or several?

Several targets (for example, AI art itself and the companies behind it) multiply both the LLM
calls and the hand-labeling.

Suggestion: start with one, "AI-generated art".

Decision:

### 3. One comment per LLM call, or several?

With one per call, 2,000 comments could need up to 4,000 calls across relevance and stance.
Batching saves quota, but the model may mix up comments, so we should test it on the gold set.

Suggestion: send small batches of comments from the same video.

Decision:

### 4. Which LLM provider and model?

It must fit a free tier. Check the current request limits before choosing.

Decision:

### 5. Who holds the main database?

Two separate local databases would split the gold labels and could produce clashing IDs.

Suggestion: one person's machine holds the main copy and does the publishing.

Decision:

### 6. How do we build the gold set?

- How many comments?
- Do we both label some of the same comments, to measure how often we agree?
- Whose label counts when we disagree?

The first run has to crawl before we can label anything, so its evaluation step will be skipped.

Decision:

### 7. What do we publish?

The plan is to leave out usernames and, by default, comment text. YouTube comment IDs should
stay out too, because anyone could use them to look up both.

Suggestion: publish labels, totals and video details only.

Decision:
