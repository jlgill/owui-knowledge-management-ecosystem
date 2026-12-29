---
name: job-search-evidence-stewardship
description: Capture and reconcile James Gill's career evidence across OWUI Notes, Project Folder chats, Memories, and explicitly supplied sources. Use when confirming or correcting experience, answering job-application evidence questions, reviewing stale resume guidance, or performing an on-request Job Search evidence review.
---

# Job Search Evidence Stewardship

Maintain one trustworthy career-evidence record. The user’s explicit statements and the
reconciled primary Job Experience Note are authoritative. Assistant prose, job postings,
company research, Memories, and tailored resumes are derived material, not independent
evidence. See [references/evidence-policy.md](references/evidence-policy.md).

## Native setup

The Workspace Model supplies identity, allowed tools, and runtime configuration. Its
model-scoped Filter Function adds the durable authority and edit-safety rules. This skill
contains the capture/review procedures and output templates. There are no packaged
scripts, Terminal mirror, deployment manifest, source-hash manifest, receipt directory,
or separate guardrail files to synchronize.

## Interactive capture

Use when James supplies experience detail or a correction.

1. **Receive explicit evidence.** Preserve the exact meaning, chat context, and date. If
   wording is ambiguous, ask one focused question instead of inferring.
2. **Read before editing.** Read the primary Note whose ID is configured in the model system prompt, then locate
   the affected section and every directly related prior claim. Do not use a Note ID from
   this repository or from chat history without confirming the configured target.
3. **Prepare one scoped edit.** Preserve provenance, scope limits, negative claims, and
   superseded wording. Never replace the whole Note to make a local correction.
4. **Use native concurrency checks.** Apply a literal `replace_text` operation to the
   expected current text. If the text occurs more than once, narrow it to a unique
   surrounding passage or ask; never select an occurrence by guess. If the read or apply
   fails, stop and report the conflict.
5. **Read back.** Confirm the stored claim, provenance, and surrounding section match
   the intended result. Do not claim success before this check.
6. **Return an Evidence Delta** using
   [templates/evidence-delta.md](templates/evidence-delta.md). Identify stale derived
   Memories for review; do not rewrite them automatically.

## On-request reconciliation

Use when James explicitly asks to review or reconcile evidence. Scheduling, when wanted,
is a separate OWUI Automation that sends this request to the configured model; it is not
part of the importable artifact set.

1. Read the primary Note and the model’s configured evidence settings. Review relevant
   Project Folder conversations and explicitly supplied historical material. Treat
   Memories only as leads that require confirmation.
2. Compare statements by meaning, not file hashes. Separate supported changes,
   contradictions, missing provenance, and questions. Do not scan unrelated Notes, chats,
   files, credentials, or knowledge bases.
3. For each unambiguous correction, follow the Interactive capture read/edit/read-back
   procedure. Apply independent edits separately so one conflict cannot be hidden by a
   bulk update. Never resolve semantic ambiguity programmatically.
4. Report stale derived material, but do not update Memories or application artifacts
   without an explicit request naming the exact targets.
5. Finish with [templates/reconciliation-report.md](templates/reconciliation-report.md)
   in the resulting OWUI chat. That chat is the durable run record: it contains the
   reviewed sources, changes, read-back results, and unresolved conflicts. No additional
   receipt store is required.

## Evidence rules

- Only James’s explicit statements create `confirmed` or `partially_confirmed` claims.
- A correction supersedes only the claim it addresses. Keep old wording and link old to
  new; never delete history or silently broaden scope.
- Preserve negative claims and distinctions such as CIAM versus Workforce Identity. An
  unsuccessful search proves only that evidence was not found.
- Historical resumes can support chronology or identify questions, never confirm current
  experience. `IT Director Narrative.docx` is never evidence.
- Never tailor resumes, write cover letters, research employers, reorganize files, edit
  knowledge bases, or change models, functions, skills, or automations as part of this
  workflow.
- Do not read credential Notes, API keys, environment secrets, or unrelated personal data.

If a required native tool is unavailable, provide the proposed delta or report and state
plainly that no Note was read or changed. Never simulate a read-back or completion record.
