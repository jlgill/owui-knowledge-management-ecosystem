# Evidence policy

## Authority and provenance

1. James’s explicit statements, corrections, limitations, and negative claims are primary.
2. Reconciled entries in the configured primary Job Experience Note are authoritative when
   their source and date remain visible.
3. Explicitly supplied historical resumes can corroborate chronology or raise questions;
   they cannot independently establish experience.
4. Assistant summaries and Memories are derived and can be stale.
5. Job postings, company research, tailored resumes, and cover letters never establish
   James’s experience.

Every added or corrected claim records the exact supporting statement or a faithful
quotation, its chat/source context, and its date. Never cite an assistant response as the
source of its own claim.

## Claim statuses

| Status | Meaning |
|---|---|
| `confirmed` | James explicitly stated the claim and it has not been contradicted. |
| `partially_confirmed` | James confirmed only part of it or a narrower scope. |
| `unverified` | It appears in derived or historical material without current confirmation. |
| `negative_claim` | James explicitly said something was not true or was not done. |
| `superseded` | A later explicit correction replaces this specific claim. |
| `stale` | It was once valid but is no longer current, with date and reason recorded. |

A status never upgrades by inference. Partial experience never becomes full-platform
expertise. Scope labels such as “pilot,” “home lab,” “one app,” and “partial” remain
attached to the claim. An unsuccessful search leaves a claim unverified; it does not
create a negative claim.

## Supersession

1. Locate the exact prior claim.
2. Preserve its wording, source, and date, visibly marked `superseded`.
3. Add the corrected `confirmed` claim with its source and a reference to the old claim.
4. Record old → new in the Evidence Delta.
5. Change no related claim unless James explicitly addresses it.

If a correction could refer to several claims, stop and ask. Keep current and historical
claims distinct. Never rewrite historical resumes or application artifacts to make them
appear corrected.

## Memories and protected artifacts

A Note correction can make a derived Memory stale. Report the exact Memory and proposed
replacement, but change it only after an explicit request naming that Memory. Do not use
a Memory to supersede the Note.

Tailored resumes, cover letters, company research, historical Resume Services files,
agent configuration, and project structure are protected. Review means read and report,
not rewrite. Never treat `IT Director Narrative.docx` as evidence.

## Safe native edits

Use the current Note read as the base. A `replace_text` operation must include literal
expected text unique to the authorized region. Prefer enough surrounding context to make
the match unambiguous. Do not retry after a stale/concurrent update without reading the
Note again. After a successful update, read the same Note/page and verify both the new
claim and the immediately surrounding content.

No local validator or hash receipt is needed for these checks: the Note tool performs the
literal match, and the read-back verifies stored state. These checks do not replace human
review of semantic ambiguity.
