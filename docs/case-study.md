# When a résumé leaves a question open

A recruiter needs to know whether an integration engineer has handled failed API requests. The application mentions monitoring failures, but says nothing about retries. What should the recruiter ask next?

This walkthrough uses the [fictional application in the README](../README.md#example-request) and a hypothetical requirement. It explains the workflow logic. No candidate was assessed and no live model output is shown.

## Evidence a recruiter can check

Suppose the role requires experience implementing retries for failed API requests. The applicant writes, “Built production workflows and monitored failures across cloud services.”

| Question | What the record supports |
| --- | --- |
| Has the applicant worked with integrations? | The résumé mentions hands-on API integration work. |
| Has the applicant monitored failures? | The screening answer explicitly describes monitoring. |
| Has the applicant implemented retries? | The application leaves this open. Ask for a specific example. |

**Suggested recruiter follow-up**

> Could you walk me through a failed API request you handled? How did you decide whether to retry it, and how did you avoid processing the same request twice?

The recruiter decides whether to ask this question. The workflow has no action that sends it.

## How the workflow handles the gap

```mermaid
flowchart TD
    A["Retrieve job requirements"] --> B{"Authorized context available?"}
    B -->|No| C["Stop and log the gap"]
    B -->|Yes| D{"All must-haves supported?"}
    D -->|Yes| E["Apply weighted scorecard"]
    D -->|No| F["Record missing evidence"]
    E --> G["Independent AI review"]
    F --> G
    G -->|Flagged| H["Request human review"]
    G -->|Validated| I["Apply deployment policy"]
```

1. The [job context worker](../workflows/job-context-rag-worker.json) looks up the requirements for the supplied job ID. Without authorized coverage, the orchestrator records `NO_RAG_COVERAGE` and stops evaluation.
2. The [eligibility worker](../workflows/eligibility-screening-worker.json) checks each required skill against explicit evidence. If it flags the retry requirement as missing, the orchestrator skips the weighted scorecard and submits the eligibility finding for review.
3. The [orchestrator](../workflows/candidate-screening-orchestrator.json) routes a supervisor objection to human review. A validated finding in the example’s phase 0 stays in shadow mode. The audit trail lets a reviewer trace the finding back to the application.

## How to test the distinction

Use fictional data in a staging environment. Configure the hypothetical requirement in your own test knowledge base and start with the original application. Then try a second application with a distinct test ID and add this sentence to the screening answer.

> I implemented retries for temporary API failures and used a request ID to prevent duplicate processing.

Compare the evidence the worker cites in each run. The second answer gives the reviewer a concrete claim to verify. Check that the first run never attributes that claim to the original applicant. Review any discrepancy before enabling the workflow.

The public exports require local configuration. They leave candidate communication, changes to recruiting records and hiring decisions with the recruiting team.

[Project overview](../README.md) · [Setup](setup.md) · [Decision bands and deployment phases](architecture.md#decision-bands)
