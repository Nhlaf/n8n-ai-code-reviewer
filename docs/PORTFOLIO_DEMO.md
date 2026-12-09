# Portfolio demonstration guide

## Workflow

```mermaid
flowchart LR
  A[Form input] --> B[HTTP request]
  B --> C[Groq LLM code review]
  C --> D[Quality scores and recommendations]
  D --> E[Email delivery]
```

## Evidence already available

The main README includes a real n8n workflow screenshot and a screenshot of the email output using GitHub-hosted images.

## Additional evidence to capture

- A screenshot of the submitted form using a **public, non-sensitive Java example**.
- An n8n execution view showing successful nodes (without credentials, emails or tokens).
- A before/after example demonstrating the submitted code and review output, with personal addresses hidden.
- An optional 30–60 second screen recording showing one execution.

Use the [exported workflow](../ai-code-reviewer.json) for import. Update credentials within your own n8n instance; never publish real credentials or provider keys.

## Validation

The CI workflow checks JSON validity and required exported n8n fields, **not** actual execution or LLM review quality. Test a full run manually after configuring the workflow.

## Known limitation

The existing README notes that the source-fetch URL is configured in the HTTP node rather than completely dynamic. Don't claim arbitrary form URLs work until that implementation is verified.
