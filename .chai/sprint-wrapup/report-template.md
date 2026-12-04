# Sprint wrap-up preview template

Rules version: pilot-v3.2.

Use with the [analysis rules](analysis-rules.md) and [config.json](config.json). Replace or omit all double-brace placeholders as instructed. Return one logical private response: the concise team-facing preview followed by a private coverage appendix. This layout does not authorise channel publication.

## Rendering conventions

- Reply in the existing authorised DM, or use a private host artifact. Do not create a report parent/thread.
- Use the five exact headings. Keep the summary to two sentences and each finding short. Apply the configured ceilings: three findings per non-action section, up to three recorded actions and three suggestions. Empty sections are valid.
- Use real direct Slack-native links, such as `<https://example.atlassian.net/browse/DEMO-123|DEMO-123>`. The example is syntax only. Every distinct event in a grouped finding needs its own date and citation.
- In the main report label facts, interpretations and action types, but keep carried-forward/new labels and issue review states in the appendix.
- Dates/times in the main report may be shortened in UTC if meaning and chronology remain clear; retain exact timestamps and evidence references in the private ledger. Keep a claim's necessary qualifications beside it.
- Plain owner names only; no automatic mentions. Keep full issue-key lists and raw evidence out of the main report.
- Omit unreproducible counts; never substitute zero. Do not include historical delivery totals.
- Send readable content without these authoring notes, placeholder braces or example code fences. Split a long ordinary reply only as required, keeping it in the same private conversation. The appendix is separate in layout, not an extra publication.

## Main preview

```text
*PREVIEW — {{SPRINT_NAME}} wrap-up*
Window: {{START_UTC}} → {{ACTUAL_CLOSE_UTC}}
Selection: {{VERIFIED_OR_PROVISIONAL_AND_SHORT_REASON}}

{{ONE_OR_TWO_SUPPORTED_SUMMARY_SENTENCES}}

*What went well*
• [{{FINDING_ID}}] [Recorded fact] {{SUPPORTED_OUTCOME}} — {{EVENT_UTC}}. {{DIRECT_SOURCE_LINKS}}. {{NECESSARY_QUALIFICATION}}

*What didn’t go well*
• [{{FINDING_ID}}] [Recorded fact] {{DOCUMENTED_SETBACK_AND_RECORDED_EFFECT}} — {{EVENT_OR_REPORT_UTC}}. {{DIRECT_SOURCE_LINKS}}. {{NECESSARY_QUALIFICATION}}

*Where are you stuck / confused? Challenges / Blockers?*
• [{{FINDING_ID}}] [Recorded fact] {{REPORTED_CHALLENGE}} — {{REPORT_UTC}}. Resolution: {{SUPPORTED_RESOLUTION_OR_UNVERIFIED}}. {{DIRECT_SOURCE_LINKS}}

*What have you learnt?*
• [{{FINDING_ID}}] [Recorded fact] {{EXPLICIT_DISCOVERY_DECISION_OR_CONCLUSION_AND_RECORDED_IMPLICATION}} — {{RECORDED_UTC}}. {{DIRECT_SOURCE_LINKS}}

*Action*
• [{{ACTION_ID}}] [Recorded action] {{DOCUMENTED_FOLLOW_UP_AND_SUPPORTED_PROGRESS}} — {{EVENT_UTC}}. {{DIRECT_SOURCE_LINKS}}. Owner/date: {{RECORDED_VALUES_OR_NOT_RECORDED}}.
• [{{ACTION_ID}}] [Suggested action] {{CONCRETE_NEXT_STEP}}. Addresses {{FINDING_IDS_AND_SOURCE_LINKS}}. Owner/date to agree.

*Evidence note*
{{BRIEF_INVENTORY_REVIEW_SCOPE_AND_MATERIAL_SOURCE_LIMITS}}. No status-at-closure delivery totals.
```

Repeat only the finding/action patterns supported by evidence, within the configured ceilings. Use Interpretation instead of Recorded fact for an allowed, explicitly qualified interpretation. A Recorded fact may attribute what a source reported without independently proving its technical cause.

For uncertified selection use “Provisional — most recent usable returned closed candidate; {{MISSING_GUARANTEE}}.” Use an unqualified latest-closed claim only when the rules' selection proof exists. The summary must follow from the findings, not inferred team sentiment.

For a reported challenge without reliable historical resolution say “Resolution by closure unverified.” Do not present an unanswered comment or current status as proof it remained open.

A passing test/lab exercise without a recorded discovery is not a lesson. A merge is not shipment. A mitigation that predates a setback comment must not be described as caused by that comment without supporting evidence.

## Empty states

Use the appropriate sentence under each heading instead of a fabricated finding:

- What went well: “No qualifying positive outcome or improvement was documented in the collected evidence.”
- What didn’t go well: “No qualifying setback was documented in the collected evidence.”
- Where are you stuck / confused? Challenges / Blockers?: “No qualifying challenge or question was found in the collected evidence.”
- What have you learnt?: “No explicit lesson was documented in the collected evidence.”
- Action: “No recorded follow-up or sufficiently supported suggested action was identified.”

These are statements about the inspected evidence. Unknown discussion coverage is not evidence that the team held no discussions.

## Private coverage appendix

Include this after the main report in the same private conversation or private artifact. Do not repeat the main narrative or dump full issue-key lists. Use one short project line per project rather than a wide Slack table. Replace unknown counts with Unknown, not guessed values.

```text
*Private coverage appendix — pilot-v3.2*
Board: {{BOARD_LABEL_AND_ID}} | Sprint: {{SPRINT_ID}}
Selected: {{SELECTED_AT_UTC}} | Generated: {{GENERATED_AT_UTC}}
Window/selection: {{METADATA_SOURCES_AND_LISTING_OWNERSHIP_RANKING_LIMITS}}.

Inventory: {{REPRODUCIBLE_UNIQUE_COUNT_OR_UNKNOWN}} distinct visible issues.
Coverage: {{COMPLETE_FOR_VISIBLE_QUERY_PARTIAL_OR_UNKNOWN}} — {{PAGING_AND_TERMINAL_RECEIPT_OR_GAP}}.
{{PRIOR_COUNT_CHANGE_AND_OBSERVED_REASON_IF_APPLICABLE}}

Scope: issue context/comment pages, direct PR/MR screening and claim-specific linked evidence; exhaustive CI history is outside the default scope.
Review states: Reviewed to scope {{R}}; Limited by unavailable evidence {{L}}; Pending {{P}}; Not started {{N}}.
Projects:
• {{PROJECT}}: retrieved {{TOTAL}}; reviewed {{R}}; limited {{L}}; pending {{P}}; not started {{N}}.
Reconciliation: {{ACTUAL_CHECK_OF_UNIQUE_STATES_AND_PROJECT_TOTALS_OR_UNKNOWN}}.

Source limits: {{UNAVAILABLE_REQUIRED_READS_AND_THEIR_EFFECT}}.
Remaining accessible work: {{PENDING_READS_OR_NONE}}.
Stop reason: {{SCOPE_FINISHED_FOR_RETRIEVED_SET_OR_SPECIFIC_EXECUTION_LIMIT}}.
PRs/CI: {{CLAIM_SPECIFIC_EVIDENCE_AND_ANY_MATERIAL_GAPS}}.
Discussions: {{SEARCH_SCOPE_MESSAGE_CITATIONS_OR_NO_USABLE_HITS_AND_COVERAGE_FRESHNESS_LIMITS}}.
Provenance: {{FINDING_IDS_WITH_NEW_OR_VERIFIABLY_REUSED_SOURCE_REFERENCES_AND_RELEVANT_REVIEW_STATE}}.
Private ledger: {{ACTUAL_LEDGER_LOCATION_OR_REFERENCE_OR_STORAGE_LIMITATION}}.
{{NOTE_THAT_FINDINGS_ARE_A_SELECTION_IF_APPLICABLE}}

Acceptance:
• Workflow and window: {{PASS_PARTIAL_OR_FAIL_AND_REASON}}.
• Inventory: {{PASS_PARTIAL_OR_FAIL_AND_REASON}}.
• Review scope: {{PASS_PARTIAL_OR_FAIL_AND_REASON}}.
• Evidence and classification: {{PASS_PARTIAL_OR_FAIL_AND_REASON}}.
• Presentation and boundary: {{PASS_PARTIAL_OR_FAIL_AND_REASON}}.

Loaded: {{REPOSITORY_AND_EXACT_COMMIT}} | pilot-v3.2.
Private inputs/storage: {{ACTUAL_RUN_ONLY_OR_VERIFIED_CONFIGURATION_AND_STORAGE_STATUS}}.
```

Use the definitions in the analysis rules. Every retrieved issue has exactly one state, and each project's four states sum to its retrieved count. The global counts equal the sums of the project counts. Reviewed means reviewed to the bounded scope; Limited means inaccessible required evidence remains after all other accessible required work finished. Pending means accessible required work remains. Neither Limited nor Pending means that every specific finding from that issue is invalid.

Only claim the accessible scope finished when Pending and Not started are both zero, with source limits retained. An incomplete inventory still prevents a whole-sprint coverage claim. A properly disclosed provisional selection can pass its check. Do not invent a saved ledger, claim durable cross-run storage, or label unavailable evidence as completed review.

## Diagnostic only when minimum inputs are missing

Missing changelogs, board-column mapping, exhaustive PR/CI history or Slack coverage alone must not cause this diagnostic.

```text
*PREVIEW — Sprint wrap-up unavailable*
Board: {{BOARD_ID_OR_UNKNOWN}}
Missing minimum: {{RUNTIME_INPUT_USABLE_CANDIDATE_WINDOW_OR_SUCCESSFUL_ISSUE_QUERY}}
Observed: {{VERIFIED_PROGRESS}}
Needed next: {{SPECIFIC_READ_OR_CLARIFICATION}}
```

Return the diagnostic in the existing authorised private conversation. Do not publish a new channel post.
