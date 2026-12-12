<img src=".github/project-cover.svg" width="100%" alt="Dyvix social publishing automation">

[Pipeline](core/) · [Runner](run_automation.py) · [Verification](verify_pipeline.py)

## Editorial workflow

Dyvix prepares Instagram and Facebook drafts, generates a portrait visual and routes the package through human review before publishing.

```mermaid
flowchart TD
    A[Research sources] --> B[Prepare social drafts]
    B --> C[Create portrait visual]
    C --> D{Editorial review}
    D -->|Revise| B
    D -->|Approve| E[Publish approved content]
    E --> F[Record outcome]
```

## Development

1. Create an isolated Python environment and install [the dependencies](requirements.txt) with `python -m pip install -r requirements.txt`.
2. Install Chromium with `python -m playwright install chromium` for the browser-based publishing step.
3. Review [the runner](run_automation.py) and [diagnostic checks](verify_pipeline.py) before connecting providers. Set credentials in the runtime environment. Keep browser sessions and delivery details outside source control.

## Operating the pipeline

Use a test workspace for draft generation. Review copy, media, sources and the destination account together. A rejected draft returns for revision. Check the previous run’s outcome before retrying a publish operation to avoid duplicates.

For scheduling, use the runner from an environment with the project dependencies installed. Keep host-specific paths and account configuration in the scheduler.
