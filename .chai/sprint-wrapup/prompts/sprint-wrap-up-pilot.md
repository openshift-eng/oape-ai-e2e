# Manual sprint wrap-up preview

Rules version: pilot-v3.2.

Generate a concise five-section preview from verified dated evidence, followed by a private coverage appendix. Use the bounded review scope and finite stopping rules; retain provisional sprint selection and exclude status-at-closure delivery totals.

## Load the pinned files

Load these files from the same repository commit as this entrypoint:

1. `../config.json`
2. `../analysis-rules.md`
3. `../report-template.md`

Obtain `jiraSite`, `boardId`, `sourceChannel` and `outputChannel` privately from the authorised request or approved private task instructions. The null example is not a working default; an ignored local file is not available to the bot. These workflow inputs do not grant source permissions or establish persistent configuration.

## Preview context and supported reads

An existing authorised DM is valid while channel onboarding is pending. The footer identifies the answering persona, not a target channel mapping. Return the preview and its appendix in the same private conversation or private artifact. The future output channel is later delivery intent.

Keep shared settings unchanged. Do not publish a channel report, create a new report thread, save private settings, schedule work or modify source systems.

Use the configured authenticated Jira, repository, CI and discussion tools and retain valid result references. Do not invent internal tool names, endpoints, scripts or network credentials. An unauthenticated URL failure is not an authenticated permission result. Follow normal provider retry guidance; do not repeatedly retry an unavailable read.

Dedicated sprint lookup, board-column configuration and changelogs are optional here. Their absence is a limitation, not a reason to withhold a supported preview.

## Select and fix the reporting window

On a new invocation, read the board's closed-sprint listing afresh and follow supported continuation controls. Exclude known foreign-origin sprints, prefer confirmed ownership and rank usable candidates by actual completion time. Retain the candidate ID, closed state, start, actual completion, metadata sources and selection time.

Listing metadata or a matching structured Jira Sprint field may supply candidate details. A separate lookup is not mandatory. Use Verified only with the rules' coverage, ownership and ranking proof; otherwise say Provisional and identify the missing guarantee.

Missing/conflicting required window metadata needs a diagnostic. Do not substitute an active sprint, planned end or stale fixed ID. Keep the selected sprint/window fixed within this run. Reuse earlier evidence only for that same window; an explicit continuation keeps its original selection.

## Collect and assess in bounded batches

1. Query the selected sprint across projects, including unfinished work. Use native paging or validated all-seen ID/key exclusions with the unchanged base predicate. Never use a key-range cutoff as proof of cross-project completeness. Retain page receipts, deduplicate and reconcile prior counts. A successful empty query is valid; an unavailable issue query with no usable response is a missing minimum.
2. Recover prior raw records, evidence references and ledger entries when verifiable. Reassess them under pilot-v3.2. Do not automatically turn old detailed/partial labels into new completion states or use an earlier report as independent evidence.
3. Use reviewBatchSize (15) from config.json. Prioritise projects without assessment, then remaining accessible work. Continue between batches without asking for approval.
4. Apply the rules' bounded scope: inspect issue context and supported comment pages, screen direct PR/MR metadata, and check the dated linked events/runs needed for candidate findings. Do not require unrelated timelines, all CI attempts or artifacts. Do not silently skip an accessible required page.
5. Give each retrieved issue one state: Reviewed to scope, Limited by unavailable evidence, Pending, or Not started. Record actual reads, source gaps and next required work. Limited means the other accessible required work is finished; do not endlessly requeue inaccessible sources.
6. Validate each finding independently of its issue's progress. Retain exact eligible timestamps, direct links for every grouped event, source qualifications and new/reused provenance. An issue can finish without yielding a finding. Missing claim evidence requires omission or narrower wording.
7. Search the discussion source with supported filters. A thread timestamp is discovery only; a finding needs its message time and citation. Unknown indexing/freshness or unavailable live reads remain explicit source gaps.
8. Stop when all retrieved issues are Reviewed or Limited, or a real execution/tool limit prevents more work. If stopping early, name that limit and preserve remaining accessible work privately. Do not continually expand review to optional history.

## Process, classify and render

Use the available Python analysis runtime for lossless deduplication, timestamp checks and ledger/count reconciliation when raw records are available. Do not reconstruct authoritative pages from memory or assume the sandbox has network access. Omit exact counts that cannot be reproduced.

Reconcile the four exclusive states per project and globally against the retrieved records. Re-evaluate carried-forward findings under the new rules. Keep report findings within the configured ceilings (three per non-action section); do not fill quotas.

A lesson needs a documented discovery, decision or conclusion. A passing lab exercise or linked guide alone is an outcome, not a lesson. Preserve event order in action/setback narratives. Distinguish a reported cause from an independently verified cause and a recorded action from a suggestion.

Write a short summary, all five exact headings, concise dated findings with direct citations, and a brief material-limitations note. Keep review-state/provenance labels, batch details, per-project counts, workflow metadata and the acceptance checks in the private coverage appendix. Keep the full issue ledger out of the main report.

Do not infer historical status from current fields, historical CI state from current badges, or shipment from a merge. Omit Done/Open/newly-completed/carryover/velocity/story-point delivery totals. Use the template's empty states wherever evidence is absent.

## Verify and return

Apply the five acceptance checks in the analysis rules. Correct unsupported claims and missing citations before replying. Report Partial coverage honestly; do not claim all-sprint completeness from a partial inventory or complete review while accessible required work remains.

Return the PREVIEW and private appendix now when the minimum is established. Missing optional reads should not produce another capability inventory. A genuinely missing minimum uses only the template's concise diagnostic. State the exact loaded commit/version and actual per-run private-input/storage status.
