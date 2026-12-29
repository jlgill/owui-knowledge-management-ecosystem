# OWUI Knowledge Management Ecosystem

A small, native [Open WebUI](https://github.com/open-webui/open-webui) ecosystem for
maintaining trustworthy job-search evidence. One Git repository holds the three deployable
artifact types; Open WebUI remains the system of record for configuration, evidence, and
review history.

**Current component: Job Search Evidence Stewardship.** It captures James Gill’s explicit
career statements and corrections, applies scoped Note edits with read-back verification,
and reviews stale derived guidance on request.

## Why this design

The earlier implementation treated one workflow as a source package, Workspace Skill,
Terminal mirror, custom deployment pipeline, source-hash state machine, receipt store,
and code-action program. Those layers duplicated policy and had to be synchronized. This
version keeps only three native artifacts:

| Artifact | Responsibility |
|---|---|
| Workspace Model | Identity, instance bindings, native tools, user-facing workflow |
| Filter Function | Model-scoped, stateless authority and scoped-edit invariants |
| Workspace Skill | Capture/review procedures, evidence policy, output templates |

There are **no packaged Python helpers, Terminal mirror, `deployment.json`, source
manifests, hash-based reconciliation, `runs/` receipts, standalone automation code,
duplicate prompt exports, or separate guardrail files**. A prompt action can optionally
schedule the same on-request review, but no automation is part of the importable bundle.

```text
owui-knowledge-management-ecosystem/
├── models/
│   └── models.json                 # Portable Workspace Model import
├── functions/
│   └── functions.json              # Filter Function source + Valves
├── skills/
│   └── job-search-evidence-stewardship/
│       ├── SKILL.md
│       ├── references/
│       │   └── evidence-policy.md
│       └── templates/
│           ├── evidence-delta.md
│           └── reconciliation-report.md
├── tests/
│   └── test_artifacts.py           # Synthetic, standard-library checks
└── docs/
    └── migration.md                # Controlled replacement of the earlier build
```

## Requirements and limits

- Tested against the Open WebUI **0.14.3** API/export shapes, not every OWUI release.
- An administrator imports Functions and Skills. Model import requires the appropriate
  workspace permission. The base model ID must exist on the destination instance.
- The public model contains placeholders for the private primary Note and Project Folder.
  Configure those in its system prompt before use. It has no machine binding, knowledge
  attachment, connector tools, credentials, private evidence, or live IDs.
- This is not a unified OWUI deployment bundle. OWUI still manages Models, Functions, and
  Skills separately. Git is the source; each artifact is imported through its native path.
- The JSON imports are additive/update-oriented examples. **Do not use destructive `/sync`
  endpoints with these one-item lists**; they could delete unrelated instance artifacts.
- `functions/functions.json` is the only Function source. Edit its `content` directly
  (or edit in OWUI and export the updated artifact). No runtime copy or regeneration step
  is needed.

## Deploy

Set environment variables locally; never commit them.

```bash
export OWUI_URL='https://your-open-webui.example'
export OWUI_KEY='your-admin-api-key'
```

### 1. Import the Skill

In **Workspace → Skills**, open the Create menu and choose **Import from URL**. Supply the
GitHub folder URL for `skills/job-search-evidence-stewardship`. Review the files and import
as `job-search-evidence-stewardship`. On updates, use the native replace/update flow and
review the new version. For scripted workflows, `owui skills get <id>` can retrieve
a Workspace Skill after native import; it does not create a Terminal mirror.

### 2. Create and scope the Filter Function

Review the Function’s `content` in `functions/functions.json`. To create it through the API,
send one Function object to the non-destructive create endpoint:

```bash
python3 - <<'PY' > /tmp/owui-function-create.json
import json
from pathlib import Path
function = json.loads(Path('functions/functions.json').read_text())[0]
# Activate and scope deliberately after import review.
for key in ('is_active', 'is_global'):
    function.pop(key, None)
print(json.dumps(function))
PY

curl -fsS -X POST "$OWUI_URL/api/v1/functions/create" \
  -H "Authorization: Bearer $OWUI_KEY" \
  -H "Content-Type: application/json" \
  --data-binary @/tmp/owui-function-create.json
```

For an existing Function, read its current version and use the native update endpoint
instead of creating a duplicate. Do not POST this one-item export to `/functions/sync`.

Activate `job_search_evidence_guardrails`, leave **Global off**, and enable it for
`job-search-evidence-steward` in the model’s Functions selection. Its `target_model_id`
Valve is a second scope check; the OWUI model association is the primary activation control.
The function does not call tools, APIs, Notes, files, or the network.

### 3. Import and configure the Model

```bash
python3 - <<'PY' > /tmp/owui-models-import.json
import json
from pathlib import Path
models = json.loads(Path('models/models.json').read_text())
print(json.dumps({'models': models}))
PY

curl -fsS -X POST "$OWUI_URL/api/v1/models/import" \
  -H "Authorization: Bearer $OWUI_KEY" \
  -H "Content-Type: application/json" \
  --data-binary @/tmp/owui-models-import.json
```

Before use, edit the model system prompt and replace:

- `REPLACE_WITH_PRIMARY_JOB_EXPERIENCE_NOTE_ID`
- `REPLACE_WITH_JOB_SEARCH_PROJECT_FOLDER_ID`

Confirm the attached Skill and model-scoped Function. Choose a suitable base model if the
example’s Ollama Cloud model is unavailable. Do not attach a knowledge base: historical
resumes enter a review only when explicitly supplied.

### Updating

Edit the artifact in Git and import only that artifact. There are no generated files or
second copies to keep in sync.

After each import, read the artifact back in OWUI and compare the intended fields/source.
Do not create a second machine mirror merely to execute the Skill; this Skill is procedural
and uses native tools.

## Use

Interactive capture:

> Correction: the platform supported 45 test mailboxes, not 40. This was in the lab.

The Steward reads the configured Note, preserves the old claim as superseded, applies one
uniquely matched edit with provenance and scope, reads it back, and returns an Evidence
Delta. Ambiguous wording or edit targets stop the write.

On-request review:

> Review my career evidence for contradictions and stale guidance.

The Steward reads only configured/relevant sources, applies only unambiguous authorized
corrections, reports stale derived material without rewriting it, and leaves the report in
the resulting OWUI chat. That chat is the run record.

## Test and security review

```bash
python3 -m unittest discover -s tests -v
```

Tests use synthetic request bodies only. They verify JSON structure, portable/no-secret
configuration, executable import content, Filter scoping/idempotence, and preservation of
unrelated request messages. They do not contact OWUI or process real career evidence.

Before publishing changes, review prompts and fixtures for private IDs or evidence. Keep
`OWUI_KEY`, Notes, Memories, resumes, and run chats out of Git. See
[docs/migration.md](docs/migration.md) for replacement guidance and honest limitations.
