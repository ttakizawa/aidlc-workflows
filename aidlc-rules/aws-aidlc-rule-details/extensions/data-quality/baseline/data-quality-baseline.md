# Baseline Data Quality Rules

## Overview

These data quality rules are MANDATORY cross-cutting constraints for data pipeline / batch-processing projects. They exist to move output verification away from human eyeballing and toward machine-checkable postconditions (Compartment 2), so the agent can run a self-correction loop (generate → verify → fix) within the range these postconditions cover.

**Enforcement**: At each applicable stage that produces or modifies a data output (a table, view, extract, or file), the model MUST verify compliance with these rules before presenting the stage completion message to the user.

**Executable verification only**: Every rule's Verification MUST be expressed as an executable artifact — a dbt test, a SQL assertion, or a script that returns pass/fail deterministically. Natural-language-only verification is NOT acceptable for these rules. This is what makes the rules a self-stopping gate rather than an LLM judgment call. The `dq-verify` skill (`.claude/skills/dq-verify/`) is the reference execution mechanism.

### Blocking Data Quality Finding Behavior

A **blocking data quality finding** means:

1. The finding MUST be listed in the stage completion message under a "Data Quality Findings" section with the DQ rule ID and description
2. The stage MUST NOT present the "Continue to Next Stage" option until all blocking findings are resolved
3. The model MUST present only the "Request Changes" option with a clear explanation of what needs to change
4. The finding MUST be logged in `aidlc-docs/audit.md` with the DQ rule ID, description, and stage context

If a DQ rule is not applicable to the current output (e.g., DQ-06 when the output is not partitioned), mark it as **N/A** in the compliance summary — this is not a blocking finding.

### Default Enforcement

All rules in this document are **blocking** by default. If any rule's verification criteria are not met, it is a blocking data quality finding — follow the blocking finding behavior defined above.

### Verification Criteria Format

Verification items are plain bullet points describing compliance checks, each backed by a named executable artifact. They are distinct from the `- [ ]` / `- [x]` progress-tracking checkboxes used in stage plan files. Each item should be evaluated as compliant or non-compliant during review.

---

## Rule DQ-01: Row Count and Freshness

**Rule**: Every output table MUST satisfy freshness and volume expectations:

- The latest data timestamp (e.g., `max(date)` or the partition high-water mark) matches the expected run date
- The row count is within an agreed tolerance range relative to a recent baseline (e.g., day-over-day within a configured band)

**Verification**:

- A freshness test asserts `max(<date_column>)` equals the expected date (dbt `dbt_utils.recency`, or a SQL assertion)
- A row-count test asserts the count is within the configured tolerance of the baseline (dbt custom test or SQL assertion)
- The expected date and tolerance band are declared explicitly, not inferred at review time

---

## Rule DQ-02: Schema Conformance

**Rule**: The output schema MUST match its declared definition — column set, data types, and NULL constraints.

**Verification**:

- Column names and count match the declared schema (compare against `INFORMATION_SCHEMA.COLUMNS` or the dbt model contract)
- Every column's data type matches the declared type
- NOT-NULL columns contain no NULLs (dbt `not_null` test or a `count(*) WHERE col IS NULL` assertion returning 0)

---

## Rule DQ-03: Primary Key Uniqueness

**Rule**: The output MUST have zero duplicate rows on its declared primary key (or business key).

**Verification**:

- A uniqueness test on the key returns 0 duplicate groups (dbt `unique` test, or `GROUP BY <key> HAVING count(*) > 1` returning 0 rows)
- Key columns are NOT NULL (dbt `not_null` test on each key column)

---

## Rule DQ-04: Referential Integrity

**Rule**: The output MUST be consistent with its source(s) — row counts and key sets reconcile within an agreed tolerance.

**Verification**:

- A relationships test asserts every destination key exists in the referenced source (dbt `relationships` test, or an anti-join assertion returning 0 orphan rows)
- A reconciliation assertion compares source vs destination counts / distinct-key sets and confirms the difference is within tolerance
- The tolerance (exact-match vs bounded difference) is declared explicitly

---

## Rule DQ-05: Cost and Scan Bound

**Rule**: The queries that produce the output MUST stay within an agreed scan-volume / cost bound, and MUST use partitioning or clustering where the source supports it.

**Verification**:

- A dry-run of the producing query reports `totalBytesProcessed` (or the platform equivalent) within the configured bound (e.g., BigQuery `--dry_run`)
- Queries against partitioned sources include a partition filter (no unbounded full-table scans where a partition column exists)
- The scan/cost bound is declared explicitly for the output

---

## Rule DQ-06: Partition Integrity

**Rule**: For a partitioned output, the partition column MUST have no missing or duplicated partitions across the expected range.

**Verification**:

- An assertion compares the set of present partitions against the expected partition set and returns 0 missing partitions
- An assertion confirms no partition is written more than once for a single logical run (no duplicated partition on re-run)
- If the output is not partitioned, this rule is N/A

---

## Enforcement Integration

These rules are cross-cutting constraints that apply to every AI-DLC stage producing or modifying data outputs. At each such stage:

- Evaluate all DQ rule verification criteria against the outputs produced, using executable artifacts (dbt tests / SQL assertions / the `dq-verify` skill)
- Include a "Data Quality Compliance" section in the stage completion summary listing each rule as compliant, non-compliant, or N/A, with a one-line rationale for each N/A
- If any rule is non-compliant, this is a blocking data quality finding — follow the blocking finding behavior defined in the Overview
- Reference the applicable DQ rule IDs in the pipeline spec (`docs/specs/`) and in the test instructions
