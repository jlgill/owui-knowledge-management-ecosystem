# Migration from the mirrored evidence-steward build

This repository is a replacement design, not an automatic migration utility. Review it in
a test OWUI instance or with synthetic Notes before touching a live workflow.

## Re-evaluation

| Earlier layer | Problem | Replacement |
|---|---|---|
| Canonical package + Workspace Skill + Terminal mirror | Three copies and byte-sync work | One Git folder imported as one Workspace Skill |
| Six Python helpers and six helper test modules | Reimplement native reads, scoped writes, and run state | Native Note literal match plus read-back; small artifact/filter tests |
| `deployment.json` and verification-only checks | Exists only to maintain the mirror | Removed |
| Source manifest + content hashes | Proves bytes changed, not that meaning needs reconciliation | On-request semantic review of named sources |
| Immutable local receipts | Parallel record that can disagree with Note/chat state | Resulting OWUI chat with sources, edits, read-back, conflicts |
| Three separate guardrail files | Duplicate prompt/policy text | Skill evidence policy + one model-scoped Filter in `functions.json` |
| Standalone automation code | Extra program, tool wiring, scratch files, error branches | Optional native prompt Automation; not part of the core bundle |
| Separate system-prompt files | Another copy to reconcile | `params.system` in `models/models.json` |

The earlier 70 tests largely tested the machinery being removed. They should not be ported
merely to preserve a test count.

## Suggested cutover

1. **Snapshot configuration, not secrets.** Record the existing model ID/version, active
   Function association, primary Note ID, folder ID, and automation state through OWUI.
   Do not export credentials, private evidence, or live receipt content into this repo.
2. **Keep the old automation paused.** Do not run old and new reconciliation against the
   same Note. Pausing is reversible; deletion is unnecessary during evaluation.
3. **Back up the primary Note through OWUI’s normal export/copy mechanism.** Store that
   backup privately, outside the public repository.
4. **Import the new Skill and Function.** Use the same IDs only when intentionally
   replacing the existing artifacts after reviewing versions/diffs. Otherwise use temporary
   test IDs and a synthetic Note.
5. **Import and configure the Model.** Replace both placeholders with local IDs, verify
   the base model, attach the Skill, enable the Function only for this model, and leave
   machine/knowledge/connector bindings empty.
6. **Read everything back.** Compare model prompt/options, Function source/Valves/scope,
   and every Skill file. This is deployment verification; no hash manifest is needed.
7. **Exercise synthetic behavior.** Test an explicit new claim, a correction with old/new
   provenance, an ambiguous target (must not write), a concurrent/stale edit (fresh read),
   and read-back failure (must not claim success). Confirm unrelated Note text survives.
8. **Run one review-only live pass.** Ask for contradictions/stale guidance without write
   authorization. Review proposed deltas before allowing interactive writes.
9. **Cut over deliberately.** Only after the results are acceptable, retire the old model,
   Workspace Skill version, Terminal mirror, custom automation code, and obsolete helper
   files through their owning systems. Keep private backups according to local retention.

## Native scheduling, if wanted

Create a separate OWUI **prompt** Automation bound to the configured Steward model. Its
prompt is simply:

> Review my career evidence for contradictions and stale guidance. Report proposed changes
> and conflicts; do not update Notes or Memories unless I explicitly authorized the exact
> change in this request.

A scheduled review still consumes a model run even when nothing changed. If quiet,
change-only scheduling is essential, that is a deliberate product requirement—not a reason
to hide a manifest/receipt subsystem inside the base ecosystem. Design and approve that
separately using native automation state, and document its tradeoffs.

## Safety properties retained

- Explicit user statements remain authoritative; derived prose never confirms experience.
- Provenance, scope limits, negative claims, and superseded history remain intact.
- Semantic ambiguity stops the affected write.
- Note edits are scoped, based on a current read, and verified by a second read.
- Memories and application artifacts are not automatically rewritten.
- Credentials and unrelated personal data remain excluded.

## Deliberate tradeoffs

- Native Note tools check literal match/current state, not the meaning of an edit. Human or
  model review remains responsible for semantics.
- Chat history replaces formal receipt files, so audit queries use OWUI chats rather than
  a custom `runs/` schema.
- Model-scoped Filter enforcement depends on correct OWUI Function activation and scope;
  the Valve target check alone does not activate a Function.
- This package does not provide unattended change detection or automatic Memory repair.
  Those are intentionally excluded until their value justifies additional state.

## Public-repository boundary

Never commit private Note/folder/user/machine IDs, API URLs with credentials, tokens,
career evidence, resumes, Memories, chat exports, local run receipts, or deployment
metadata. The model placeholders and synthetic tests are intentional. Existing live
artifacts are not modified merely by cloning or importing this repository.
