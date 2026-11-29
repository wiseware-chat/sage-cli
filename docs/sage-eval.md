# sage-eval

`sage-eval` measures how well AI agents do real work on a folder of Markdown,
and what that work costs. It runs your tasks against one or more agents, each
in a fresh copy of your folder and in a sandbox, grades what the agent leaves
behind, and keeps a trace of every call so you can follow a result back to
the work that produced it.

Use it to answer questions such as: does this skill help? Does this model do
as well as the more expensive one? Does the agent find the right drive?

- [Writing an experiment](eval/experiments.md): the experiment file, its
  agents, tasks and graders, and what the sandbox allows.
- [Reading a run](eval/results.md): the run folder, `report`, `regrade` and
  `reads`.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/wiseware-chat/sage-cli/main/install.sh | SAGE_EVAL=1 sh
```

This puts `sage-eval` in `~/.local/bin` with `sage` and `sagent` (Sage's own
agent) beside it. Its agents run that `sage` and `sagent`, and the variants
of the sage skill it carries, so keep the three together from one release.

Every agent runs in a [nono](https://nono.sh) sandbox, so install nono too
(`brew install nono` on macOS). Each agent you test, such as `claude` or
`codex`, must be installed and signed in on its own.

```sh
sage-eval --help
```

Runs have been tried on macOS; the Linux builds have not yet been run against
an agent.

## Try it

This runs one session of Codex on one note, so it spends a little of your
Codex quota. In an empty folder:

```sh
mkdir -p notes && echo '# Ranking' > notes/ranking.md
```

Save this as `smoke.yaml`:

```yaml
name: smoke

agents:
  - id: codex
    command: ${sage_eval}
    args: [wrap, codex, --, "${which:codex}", app-server]
    # Where codex is installed, if not here, and the keychain it verifies
    # certificates with.
    read: [/opt/homebrew, "${env:HOME}/Library/Keychains/login.keychain-db"]
    network: [chatgpt.com, "*.chatgpt.com", api.openai.com, auth.openai.com]
    personal: ["${env:HOME}/.codex/auth.json"]
    env:
      CODEX_HOME: "{personal}"

tasks:
  - id: find-note
    fixture: notes
    prompt: |
      Which file in knowledge/ is about ranking? Write work/answer.json as
      {"file": "<name>"}.
    graders:
      - {type: json_equals, file: answer.json, pointer: /file, expected: ranking.md}
```

```sh
sage-eval run smoke.yaml
```

It prints one row, and writes everything to `runs/smoke-<unix time>/`.

## How a run is built

An experiment crosses these dimensions; each combination is a **cell**, one
session of one agent on one task:

| Dimension | What it varies | Example |
|---|---|---|
| Agent | the program being driven | `claude`, `codex` |
| Variant | a setup of that agent | `status-quo`, `with-skill` |
| Preamble | the text put before every prompt | `hint`, `no-hint` |
| Matrix | the session's config options | `model: [haiku, sonnet]` |
| Task | a prompt on a fixture, with graders | `find-note` |
| Repetition | the same cell again | `r1`, `r2` |

For each cell, the runner copies the task's fixture into the cell's
workspace as `knowledge/`, with an empty `work/`; starts the agent there in
the sandbox and sends it the prompt, recording every message in
`trace.jsonl`; grades `work/` when the agent stops or its time is up; and
adds a line to `results.jsonl`. The agent can read `knowledge/` but not
change it, and writes only in `work/`, so prompts must name those folders.

## Running an experiment

Cells multiply quickly, and each one spends real quota, so work up to a full
run:

```sh
sage-eval run experiment.yaml --dry-run      # print the cells, start none
sage-eval agents experiment.yaml             # check each agent offers the matrix's options
sage-eval run experiment.yaml --task find-note --variant with-skill --set model=sonnet --repetitions 1
sage-eval run experiment.yaml                # all of it; --ui watches it live in Sage
```

Runs go to `runs/` in the current folder, or the folder the experiment's
`runs` key names.

> [!WARNING]
> The runner approves every permission request an agent makes, so the sandbox
> is what confines it. Read
> [What the sandbox allows](eval/experiments.md#what-the-sandbox-allows)
> before pointing it at a machine with credentials you care about.
