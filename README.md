<img src=".github/project-cover.svg" width="100%" alt="Dyvix Publisher, with a post moving from research to publishing after a person approves it">

# Dyvix Publisher

A pipeline that researches a topic, writes Instagram and Facebook posts, makes a portrait image, and then waits for a person to approve the result.

[Pipeline](core/) · [Command](run_automation.py) · [Checks](verify_pipeline.py)

```mermaid
flowchart LR
    A[Research] --> B[Write] --> C[Make the image] --> D{Your review}
    D -->|Change it| B
    D -->|Approve| E[Publish] --> F[Log the result]
```

## Run it

You need Python 3.10 or newer.

```bash
git clone https://github.com/abrar225/dyvix-socialmedia-automation.git
cd dyvix-socialmedia-automation
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
cp .env.example .env
```

Add your keys to `.env`, then draft a post and open the review page:

```bash
python run_automation.py --mode generate --query "your topic"
python run_automation.py --mode review-server
```

The review page opens on port 5050. Once you approve a post, `--mode publish` sends it.

> [!WARNING]
> `--mode full` and `--auto-publish` post straight away, without a review.

## How each step works

| Step | File | Uses |
|---|---|---|
| Research | [`research.py`](core/research.py) | Tavily and Firecrawl |
| Writing | [`copywriter.py`](core/copywriter.py) | Gemini, with NVIDIA as a fallback |
| Image | [`visual_card.py`](core/visual_card.py) | A drawn 1080 × 1350 card, or an AI image |
| Notification | [`notifier.py`](core/notifier.py) | Email through Resend |
| Review | [`review_server.py`](core/review_server.py) | A local web page |
| Publishing | [`publisher.py`](core/publisher.py) | A signed-in browser, or an n8n webhook |

Browser publishing depends on how Instagram and Facebook look that day, so check the log before you retry, or you may post twice. Keep `.env` and `.auth/` private.
