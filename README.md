# Kuyruk

**Kuyruk** (Turkish for "queue") is a FastAPI job service that sends large batches of Turkish texts to an LLM without losing any of them. It comes with four pre-registered experiments. Each one finds where the usual FastAPI way breaks and measures the smallest fix.

FastAPI, PostgreSQL, a separate worker with heartbeats, Docker Compose, GitHub Actions, pytest, Ollama with Google's Gemma.

![Kuyruk at work, sped up. The sample reviews are sent, the dots fill in, a crash is simulated, a grey notice says another worker took over and nothing was lost, and the job finishes.](docs/screenshots/kuyruk-at-work.gif)

## The four findings

For each experiment I wrote a prediction **before** measuring. Then I ran the usual way and the fixed way several times, in a shuffled order. Every prediction, every run and the raw data are in [docs/experiments.md](docs/experiments.md) and `bench/data/`. A two-page summary is in [docs/write-up.md](docs/write-up.md).

| | The usual way breaks | The fix | Measured |
|---|---|---|---|
| **E1** | `time.sleep` inside `async def` blocks the event loop. With 50<!--n:e1_slow_requests--> slow requests, the slowest one in twenty `/health` answers took 252<!--n:e1_bad_s--> s | `await asyncio.sleep` | 7<!--n:e1_good_ms--> ms |
| **E2** | A job run in `BackgroundTasks` dies with the server. Killed after 20<!--n:e2_kill_at--> of 40<!--n:e2_texts--> texts, it lost 20<!--n:e2_broken_lost--> texts in all 25<!--n:e2_broken_runs--> runs and said "running" forever | A separate worker that saves each result at once and sends a heartbeat. Another worker takes over a quiet job | 0<!--n:e2_fixed_lost--> texts lost in 30<!--n:e2_fixed_runs--> runs, work resumed after about 30<!--n:e2_recovery_about_s--> s. The price is 4<!--n:e2_redone--> texts done twice (at least once) |
| **E3** | The simple Docker image was 1,331<!--n:e3_bad_mb--> MB | A slim base and cache-friendly layer order | 259<!--n:e3_good_mb--> MB. 98<!--n:e3_base_percent-->% of the saving came from the base alone. Rebuilds took 0.5<!--n:e3_rebuild_good_s--> s instead of 15.6<!--n:e3_rebuild_bad_s--> s |
| **E4** | Every guide says to cache dependencies in CI | Measure first. 20<!--n:e4_runs--> CI runs, half with the cache | 90<!--n:e4_cache_on_s--> s with it, 90<!--n:e4_cache_off_s--> s without. Downloads took 0.42<!--n:e4_download_s--> s, so the cache saved nothing |

Two smaller findings. Turkish needed 24<!--n:cost_percent_more-->% more tokens than the same reviews in English with Kuyruk's counter, and 13<!--n:cost_gemma_percent_more-->% more with Gemma's. Sending 8<!--n:at_once_most--> texts at once instead of 1<!--n:at_once_fewest--> didn't help (181<!--n:at_once_most_s--> s against 182<!--n:at_once_fewest_s--> s), because Ollama on my Mac answered one request at a time.

## Run it

```
git clone https://github.com/adarpalaoglu/kuyruk.git
cd kuyruk
docker compose up
```

Then open `http://localhost:8080`. Kuyruk starts in demo mode, with a fake AI that replays the waiting times I measured on the real one, so you don't need Ollama. Try "Simulate a crash" on a running job. The API docs are at `http://localhost:8000/docs`.

New to Docker? There is a [step-by-step guide](docs/run-it.md) for Mac and Windows, and it also explains how to switch to the real AI.

## How it works

```mermaid
flowchart LR
    B["Browser"] -->|"sends a job, watches progress (SSE)"| A["API (FastAPI)"]
    A -->|"saves the job and its texts"| D[("PostgreSQL")]
    W["Worker"] -->|"claims a job, saves each result at once"| D
    W -->|"one text per request"| AI["Gemma on Ollama"]
    W -.->|"heartbeat"| D
    W2["Another worker"] -.->|"heartbeat went quiet, take the job over"| D
```

The API only accepts jobs (`202` with a ticket) and reports on them. A separate worker claims a job with `SELECT ... FOR UPDATE SKIP LOCKED`, so two workers never take the same one. It writes each result as soon as it has it, and a heartbeat every 5<!--s:heartbeat_seconds--> seconds. A job whose heartbeat is older than 30<!--s:stale_after_seconds--> seconds, by the database's clock, is taken over and continued from its first unfinished text.

## Key decisions

All decisions, with the options I weighed, are in the [decision log](docs/decision-log.md). The main ones are these.

- [D29](docs/decision-log.md#d29--one-job-at-a-time-per-worker-a-separate-worker-process-not-backgroundtasks). A separate worker process, not `BackgroundTasks`.
- [D68](docs/decision-log.md#d68--a-job-is-stuck-when-its-heartbeat-is-30-seconds-old-by-the-databases-clock). Stuck means a heartbeat 30<!--s:stale_after_seconds--> seconds old, by the database's clock. A slow job keeps beating, only a dead worker goes quiet.
- [D19](docs/decision-log.md#d19--accept-that-one-text-may-be-done-twice-after-a-crash-at-least-once). At least once, measured, instead of a costly exactly once.
- [D14](docs/decision-log.md#d14--budget-check-and-reservation-happen-as-one-locked-step). The daily token budget is checked and reserved in one locked step, so two jobs sent in the same second can't both slip through.
- [D30](docs/decision-log.md#d30--no-celery-or-redis). No Celery or Redis. The experiments show where you would need them.
- [D06](docs/decision-log.md#d06--measure-the-real-ai-first-the-fake-replays-those-real-times). Measure the real AI first, then let the fake AI replay those times in tests and the demo.
- [D50](docs/decision-log.md#d50--the-ai-never-sees-emails-or-phone-numbers). Emails and phone numbers are masked before a text reaches the AI.
- [D22](docs/decision-log.md#d22--202-accepted-not-201-created), [D23](docs/decision-log.md#d23--another-users-job-returns-404-not-403), [D24](docs/decision-log.md#d24--live-progress-with-sse-not-websocket). `202` not `201`, `404` not `403` for another user's job, SSE not WebSocket.

## Tests and CI

pytest with an enforced coverage gate, Postgres tests against a real database, crash-recovery tests that kill the worker, and browser tests (Playwright and axe) against the full Compose setup. GitHub Actions runs all of it on every push, with actions pinned to commits and every version locked.

## Limits

Kuyruk is a test bench, not a product.

- **At least once.** After a crash, up to 4<!--s:texts_at_once--> texts are done again. With a paid AI you would pay for them twice.
- **A crash is noticed only after 30<!--s:stale_after_seconds--> seconds** of quiet heartbeat.
- **One worker runs one job at a time,** so a big job makes small ones wait.
- **The budget is an estimate.** It counts the input texts, not the prompt or the answers.
- **The masking is simple.** It catches ordinary Turkish phone numbers and emails, not every format.
- **Measured on one machine.** All AI numbers come from one MacBook Air, one model and one Ollama version.
- **Left out on purpose.** Queue software, cloud hosting and fine-tuning.

## What I'd do next

Test more kinds of failure than one worker stopping mid-job, such as several workers competing under load. Then rerun the experiments on a cloud model that serves requests in parallel, to see whether the results change when the AI is no longer the bottleneck.

## How this was built

I designed Kuyruk, made the decisions, wrote every prediction before measuring and ran every experiment. The code was written with Claude Code, an AI coding assistant, under my direction, and I reviewed every plan and change. The sample reviews are synthetic, written by Claude ([D87](docs/decision-log.md#d87--the-100-test-texts-are-synthetic-reviews-written-by-an-ai)).

## Credits and licence

MIT licence. Built on [FastAPI](https://fastapi.tiangolo.com), [SQLModel](https://sqlmodel.tiangolo.com), [PostgreSQL](https://www.postgresql.org), [uv](https://docs.astral.sh/uv/), [Docker](https://www.docker.com), [nginx](https://nginx.org), [Ollama](https://ollama.com), Google's [Gemma](https://ai.google.dev/gemma), OpenAI's [tiktoken](https://github.com/openai/tiktoken), [Playwright](https://playwright.dev), [pytest](https://pytest.org), [Ruff](https://docs.astral.sh/ruff/) and [Matplotlib](https://matplotlib.org). The interface uses the [Inter](https://rsms.me/inter/) font (SIL Open Font License). The accessibility tests use [axe-core](https://github.com/dequelabs/axe-core) (`MPL-2.0`).

Made by Adar Palaoğlu.
