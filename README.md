# stance-project

Stance detection app on a specific topic.

For a given topic, the app will crawl YouTube comments, keep the relevant ones, label each
as support, neutral or oppose with an LLM, check the labels against a hand-labeled gold set,
and show the results in a dashboard. The first topic is AI-generated art, in English.

**Status:** planning. The folders are in place, but there is no code yet. See
[docs/architecture.md](docs/architecture.md) for the plan and the open decisions.

## Folders

| Folder | Purpose |
| --- | --- |
| `config/` | Topic and pipeline settings |
| `prompts/` | LLM prompt templates |
| `db/` | Database schema |
| `backend/` | FastAPI app |
| `worker/` | Crawling, labeling and publishing |
| `eval/` | Evaluation against the gold set |
| `frontend/` | Next.js dashboard |
| `docs/` | Architecture and decisions |
| `tests/` | Automated tests |

## How to run

TODO
