# Agentic supply chain risk review

An n8n workflow for investigating supplier delays and critical stock shortages across five operating sites. This academic ONGC case study uses synthetic records. It has no connection to ONGC systems.

**Repository scope** — The importable workflow is included. The dashboard, FastAPI service, LangGraph agent, Python tools, model and datasets are separate dependencies. The workflow alone cannot run a complete investigation.

## How a review works

A planner asks which critical materials are short and whether another site could supply them. In the original prototype, Qwen3 4B running locally through Ollama selected tools through LangGraph. Python computed the figures. The planner retained responsibility for approving transfers.

```mermaid
flowchart TD
  A[Manual review] --> D[Prepare objective]
  B[Daily at 09:00 IST] --> D
  C[Dashboard webhook] --> D
  D --> E[POST /review]
  E --> F{Notifications enabled and critical shortage verified?}
  F -->|Yes| G[POST /alert with run ID]
  F -->|No| H[Return review]
```

The transfer calculation matches material IDs and limits each donor to stock above its reorder point. A candidate transfer still requires checks on condition, timing and existing commitments.

## Inspect the workflow

1. Import [the workflow JSON](ONGC_Agentic_Workflow.json) in n8n. Leave it inactive for inspection. This copy has a new webhook ID and path.
2. Inspect the two HTTP nodes. They expect a service at `http://127.0.0.1:8765` reachable from n8n. In a container, loopback refers to the container itself.
3. With a compatible backend and the test webhook listening, POST the example below to the test URL shown by the Interactive review node. Keep notifications disabled until a test mailbox and access controls are configured. Manual and scheduled reviews default to notifications enabled.

```json
{"question":"Check critical shortages and possible stock transfers","location":"Mumbai High","notify":false}
```

The review response must include boolean fields `notify` and `critical`, a numeric `verification.count` and a `run_id`. Only two true flags and a positive count trigger the alert request. The original backend rechecked the saved investigation, suppressed duplicate alerts and used Gmail SMTP. These controls require the backend. Keep the webhook private.

## Reported prototype tests

The original study used 6,000 synthetic closed orders and 120 site-material balances. The tests used the interactive webhook.

| Site | Critical shortages | Outcome |
| --- | ---: | --- |
| Mumbai High | 5 | Five proposed transfers covering 52 units. One email delivered and a repeat suppressed. |
| Ahmedabad | 0 | Review returned without an email. |

Source — *Crude Oil Dynamics in India, An Integrated Supply Chain and Agentic AI Study of ONGC*, pp. 13–18. These are recorded classroom results. The static snapshot excludes open orders and transport constraints. Some CPU runs timed out.
