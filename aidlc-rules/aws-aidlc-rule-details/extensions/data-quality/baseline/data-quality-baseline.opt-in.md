# Data Quality Baseline — Opt-In

**Extension**: Data Quality Baseline

## Opt-In Prompt

The following question is automatically included in the Requirements Analysis clarifying questions when this extension is loaded:

```markdown
## Question: Data Quality Extensions
Should data quality rules be enforced as blocking constraints for this project?

**What this extension is.** Enabling it applies a set of **machine-checkable postconditions** for data outputs — row count and freshness, schema conformance, primary key uniqueness, referential integrity, cost/scan bounds, and partition integrity (DQ-01 through DQ-06). Each rule is verified by an **executable artifact** (dbt test, SQL assertion, or script), not by human review, so the workflow can self-stop on a data quality failure and the agent can run a generate → verify → fix loop within the range these checks cover.

**When to enable.** Recommended for data pipeline / batch-processing projects where the main deliverable is a table, view, or extract, and where output verification would otherwise depend on human eyeballing.

A) Yes — enforce all DQ rules as blocking constraints, expressed as dbt tests / SQL assertions (recommended for data pipeline and batch-processing projects)

B) No — skip all DQ rules (suitable for non-data projects, PoCs, and prototypes)

X) Other (please describe after [Answer]: tag below)

[Answer]: 
```
