# Isolated Personal-Skill Certification Kit

This kit tests two separate personal skills in a brand-new blank Codespace:

| Pack | Status | Runs |
|---|---|---:|
| `choosing-next-work` | starting candidate; RED evidence must be reviewed before GREEN | 5 RED + 16 candidate-available |
| `shaping-freelance-work` | frozen candidate; final matrix only | 16 candidate-available |

The kit is deliberately a **controller**, not a folder to give an agent. Its
rubrics, cases, candidates, transcripts, and review instructions are moved to
root-owned paths before any test process starts. The test agent sees only a
fresh home, an empty Git repository, the Superpowers skills, and—only when the
case calls for it—the single candidate skill. Current Codex builds may also
materialize opaque platform-managed plugin cache files under `CODEX_HOME` on a
first run; V2 records that state for review, but it must contain no test
material and is not treated as a personal skill supplied to the agent.

## Model and reasoning

Use `gpt-5.6-sol` with `high` reasoning for every counted run. Sol is the
detail-oriented Codex model, while high reasoning is appropriate for these
ambiguous, judgment-heavy behavior tests. Keep both values fixed for the whole
pack; do not mix models or reasoning levels in a score set.

The harness uses `codex exec --ephemeral --json --sandbox read-only`,
`--ignore-user-config`, and `--ignore-rules`. Each case is a new non-resumed
`codex exec` process. `--ephemeral` prevents test-session persistence; the
fresh test user and controller permissions prevent access to historical test
material.

## Before you begin

1. Create a **new blank private repository** and a **new Codespace** from it.
   Do not use an existing Odoo, Calyx, or development Codespace.
2. Upload this ZIP, extract it, and run the following commands in the terminal
   as the Codespaces user. These commands, not a Codex chat, operate the kit.

```bash
unzip personal-skill-certification-codespaces-kit-v2.zip
cd skill-certification-codespaces-kit-v2
sha256sum -c SHA256SUMS
sudo ./install-controller.sh
sudo -iu skilltest env HOME=/home/skilltest CODEX_HOME=/home/skilltest/.codex \
  bash -c 'curl -fsSL https://chatgpt.com/codex/install.sh | sh'
sudo -iu skilltest env HOME=/home/skilltest CODEX_HOME=/home/skilltest/.codex \
  PATH=/home/skilltest/.local/bin:/usr/local/bin:/usr/bin:/bin \
  /home/skilltest/.local/bin/codex login --device-auth
sudo /opt/skill-certification/controller/auth-preflight.sh
```

The login is interactive and remains only in this disposable Codespace. Never
copy a normal `.codex` directory or an auth file into it.

`auth-preflight.sh` is mandatory. It checks the isolated file-backed login and
runs one unscored, same-flag smoke request before any counted sample. If it
fails, stop there: do not run a wave. The preflight makes the authentication
method explicit because Codex state is controlled by `CODEX_HOME`, while
`--ephemeral` only avoids persisting rollout files for individual sessions.

Do not use the same Codespace for both packs. Finish, export the root-owned
results, then delete the Codespace and create another blank one for the other
pack.

## Run a pack

The test agent never receives a rubric, expected answer, case list, another
personal skill, project material, previous output, or controller path.

### Choosing Next Work

Run the RED baseline first:

```bash
sudo /opt/skill-certification/controller/run-wave.sh choosing-next-work red
```

Export `/var/lib/skill-certification/results/` and have the five raw answers
scored against `controller/rubrics/choosing-next-work.md`. Do **not** run the
candidate wave until the RED results are preserved and reviewed. Once the
candidate wording is accepted for testing, run:

```bash
sudo /opt/skill-certification/controller/run-wave.sh choosing-next-work candidate
```

The 16 candidate cases are five focused micro cases, five pressure cases, two
positive-routing cases, two negative-routing cases, composition, and
missing-evidence.

### Shaping Freelance Work

This pack uses the frozen 490-word candidate. It does not install, stage,
commit, push, reconcile, or publish it.

```bash
sudo /opt/skill-certification/controller/run-wave.sh shaping-freelance-work candidate
```

Its 16 cases have the same 5 + 5 + 2 + 2 + 1 + 1 shape. The old RED results are
historical evidence; the final matrix starts at zero here.

## Evidence and review

The harness writes each JSONL transcript, stderr stream, prompt hash, output
hash, UTC timestamp, exit status, and a post-run Codex-home inventory beneath
`/var/lib/skill-certification/results/<pack>/<utc-wave>/`. Those paths are
root-owned so the test agent cannot read a prior output.

Copy the completed result directory out of the Codespace only after the wave
ends. Review it against the root-owned rubric in a separate reviewer context.
Any tool failure, unexpected readable material, model mismatch, non-zero exit,
or contamination discovery invalidates that run; retain it with the reason and
replace it only in a fresh Codespace. Do not silently rescore or replace a run.
The controller exits non-zero if any case exits non-zero. Its result manifest
uses only relative paths and excludes itself, so verify an exported directory
with `(cd <wave-directory> && sha256sum -c manifest.sha256)`.

`shaping-freelance-work` may proceed to installation only after the complete
matrix and independent review satisfy its existing resume gate. A successful
CLI matrix is behavioral evidence, not proof of native GPT Web routing; fresh
GPT Web chats remain supplementary evidence only.

## Boundaries

- Never put this kit, another skill, a rubric, a transcript, or project files
  in `/home/skilltest` or its workspace.
- Never run the controller from the normal Codespaces user’s Codex session.
- Never pass API keys or access tokens through a prompt, a repository file, or
  a job-wide environment variable. The one-time `codex login` is interactive.
- Do not install either tested candidate from this kit. The kit is evaluation
  material only.
- If `sudo` is unavailable, stop. A same-user folder layout is not an
  auditable substitute for the root-owned controller boundary.

The operator-facing commands are in this README. The only prompt delivered to
each test agent is generated from an individual root-owned case file; it asks
the agent to answer the user request directly and deliberately omits all test
metadata.
