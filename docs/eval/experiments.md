# Writing an experiment

An experiment is one YAML file. Unknown keys are errors, so a misspelled field
stops the run instead of being ignored.

```yaml
name: skill-check

agents:
  - id: claude
    command: ${which:sagent}
    read: [/opt/homebrew]
    network: [api.anthropic.com, statsig.anthropic.com, claude.ai, platform.claude.com]
    env:
      CLAUDE_CODE_PATH: ${which:claude}
      CLAUDE_CONFIG_DIR: "{personal}"
      CLAUDE_CODE_DISABLE_AUTO_MEMORY: "1"
      CLAUDE_CODE_TMPDIR: "{tmp}"
      CLAUDE_CODE_OAUTH_TOKEN: ${env:CLAUDE_CODE_OAUTH_TOKEN}
      SAGE_RECOVERY_DIR: "{personal}/sage"
    variants:
      status-quo: {}
      with-skill:
        files:
          .claude/skills/my-skill: ${env:PWD}/skills/my-skill

matrix:
  model: [sonnet, opus]
repetitions: 3

limits:
  concurrency: 4
  timeout_seconds: 300

tasks:
  - id: retrieval
    fixture: fixtures/kb
    prompt: |
      Which note in knowledge/ records the decision on how search results are
      ranked, and who owns that note? Write work/answer.json as
      {"id": "<note id>", "owner": "<person id>"}.
    graders:
      - {type: json_equals, file: answer.json, expected: {id: N-4, owner: P-2}}
```

## Top-level keys

| Key | Default | Meaning |
|---|---|---|
| `name` | Required | Names the run folder: `runs/<name>-<unix time>` |
| `agents` | Required, one or more | The agents to drive |
| `tasks` | One or more, or `tasks_from` | The work, each with a unique `id` |
| `tasks_from` | None | Another experiment file, relative to this one, whose tasks and sets to run, and its preambles and judges when this file has none. Not combined with `tasks` |
| `matrix` | One empty cell | Config option id to the values to try |
| `repetitions` | `1` | How many times to run each combination |
| `limits.concurrency` | `1` | Cells running at once |
| `limits.timeout_seconds` | `300` | The time limit per cell |
| `preambles` | One empty preamble, `none` | Named texts put before every prompt, each a dimension of the run |
| `sets` | None | Named id lists for `json_set` graders |
| `judges` | None | Agents that `judge` graders name |
| `sandbox` | `true` | Whether nono confines the agents and judges that do not say: `true` or `false`. See [Running without a sandbox](#running-without-a-sandbox) |
| `runs` | `runs/` in the current folder | The folder runs are written to, relative to the experiment file |

## Substitutions

These replace text throughout the raw file before it is parsed, **comments
included**:

| Form | Becomes | If it cannot |
|---|---|---|
| `${env:NAME}` | The runner's environment variable | The experiment fails to load |
| `${which:NAME}` | The program's path on `PATH` | Stays a bare name, so only that agent's cells fail |
| `${sage_eval}` | This `sage-eval` binary, for `wrap` | Always can |
| `${sage_bin}` | The folder of the `sage` and `sagent` an eval runs: `target/release` in the checkout `sage-eval` was built in, else the folder `sage-eval` is installed in | Always can |
| `${sage_skills}` | A folder holding the sage skill as `sage/`: `plugins/sage/skills` here, else a copy `sage-eval` writes once to your cache folder | Empty, with a warning |
| `${eval_dir}` | This `eval/` folder, in a `sage-eval` built from this checkout | The experiment fails to load |

So a `${env:NAME}` in a comment still has to be set, and one inside `[ ]` or
`{ }` has to be quoted. Each run saves the file as `experiment.yaml` with the
others replaced, which puts your paths in the run folder. `${env:NAME}` stays as
written, so a token stays out of it, but a secret written into the file itself
does not.

Five more placeholders are filled in for each cell, in `args` and in `env`
values: `{cwd}` is the cell's workspace, `{work}` and `{knowledge}` its two
folders, `{personal}` the agent's state folder for the run, and `{tmp}` the
cell's temporary folder.

### Paths

| Path | Relative to |
|---|---|
| A task's `fixture`, a variant's `fixtures`, a judge's `instructions`, `runs` | The experiment file |
| A variant's `exclude` | The cell's `knowledge/` |
| The keys of a variant's `files` | The cell's workspace |
| A variant's `files` sources, `command`, an agent's `personal` and `read` | Not resolved, so make them absolute |

`${env:PWD}` is the simple way to make a path absolute, as in the example at
the top. It assumes you run `sage-eval` from the folder holding those files.

## Agents

An agent speaks version 2 of the
[Agent Client Protocol](https://agentclientprotocol.com) on stdio, and runs in
the sandbox unless the experiment says otherwise. Agents that speak another interface run through a wrapper,
`sage-eval wrap`; see [Setting up the agents](#setting-up-the-agents).

| Key | Meaning |
|---|---|
| `id` | Its name in cell ids and `--agent` |
| `command`, `args` | What to start. Without a `command`, see [Default settings](#default-settings) |
| `env` | Environment for the agent, under the variant's |
| `sandbox` | `true` or `false`, in place of the experiment's |
| `read` | Files and folders it may read beyond its cell and the system's own: where it and the tools it runs are installed |
| `personal` | Files or folders copied into its state folder before the first cell, such as a login |
| `network` | The hosts it may reach; `*.` covers a domain's subdomains |
| `localhost` | `true` to let it listen on and connect to any localhost port, for an agent with a server of its own. Other services on the machine come within its reach too |
| `matrix` | This agent's own matrix, in place of the experiment's |
| `variants` | Named setups. Without any, one variant called `default` |

An agent with its own `matrix` ignores the experiment's, and `--set id=v1,v2`
replaces only rows of the experiment's. `--set agent.id=v1,v2` replaces a row of
one agent's. Use an agent matrix when setting names or values differ between
agents.

### Default settings

An agent with the `id` `antigravity`, `claude`, `codex`, `pi` or `vibe` and no
`command` takes its settings from `agents/<id>.yaml` in this repository:
`command`, `args`, `env`, `read`, `network`, `localhost` and `personal`. So this
is a whole agent:

```yaml
agents:
  - id: claude
    matrix: {model: [sonnet]}
```

A key you set replaces the default, except `env`, which goes over the default's
variables. The files hold how to run an agent, so an experiment still names its
own `matrix` and `variants`, which are what it compares. The run's
`experiment.yaml` holds the result, so it records what ran.

The defaults are built into `sage-eval` and name `${sage_bin}` and
`${sage_skills}`, so they also work for a `sage-eval` installed from a release,
with `sage` and `sagent` beside it. An agent with a `command` takes no
defaults; see [Setting up the agents](#setting-up-the-agents).

### Variants

| Key | Meaning |
|---|---|
| `meta` | Sent as `_meta` on `session/new`: agent-specific session setup |
| `env` | Laid over the agent's `env` |
| `args` | Arguments after the agent's own; for a wrapped agent, after the wrapped program's |
| `exclude` | Fixture files to remove from `knowledge/`. Files only |
| `files` | Files or folders copied in after the fixture: workspace path to source path |
| `fixtures` | Runs a task's fixture on another instead: `{fixtures/a: fixtures/b}` |

### Keeping a comparison clean

A comparison is only as clean as what the variants leave out:

- **Your settings.** The agent's state folder for the run replaces its usual
  one, so your settings and skills stay out: set `CLAUDE_CONFIG_DIR`,
  `CODEX_HOME`, `PI_CODING_AGENT_DIR` or `VIBE_HOME` to `{personal}`, and copy in
  only the login through `personal`.
- **Memory.** All of a run's cells share that folder, so a memory one cell saved
  would reach the next. For Claude Code, set
  `CLAUDE_CODE_DISABLE_AUTO_MEMORY: "1"`.
- **The `sage` command.** To compare with and without Sage, its absence has to
  be real. If `sage` is on your normal `PATH`, a status-quo variant that uses
  `${env:PATH}` can still run it. Keep `sage` out of that `PATH`, and add its
  folder only in the variants meant to have it:

  ```yaml
  variants:
    status-quo:
      env:
        PATH: ${env:PATH}
    with-sage:
      env:
        PATH: ${env:PWD}/sage-bin:${env:PATH}
  ```

### How a session runs

The runner initializes the agent, opens a session in the workspace with the
variant's `meta`, sets the cell's matrix values as config options, and sends one
prompt. A value the agent does not offer gives the cell the status
`unsupported`, never a substitute. `sage-eval agents <experiment>` prints what
each variant offers.

An agent that only speaks version 1 of the protocol cannot be driven.

### Setting up the agents

| Agent | `command` and `args` | State and login | `read`, besides its install |
|---|---|---|---|
| Claude Code | `sagent`, Sage's own agent, which drives the `claude` CLI | `CLAUDE_CONFIG_DIR: "{personal}"`, and a token in `CLAUDE_CODE_OAUTH_TOKEN` | |
| Codex | `${sage_eval}`, `[wrap, codex, --, "${which:codex}", app-server]` | `CODEX_HOME: "{personal}"`, with `personal: ["${env:HOME}/.codex/auth.json"]` | The login keychain, to verify certificates |
| Antigravity | `${sage_eval}`, `[wrap, antigravity, --, "${which:agy}"]`, and `localhost: true` for its own server | `AGY_HOME: "{personal}"`; it signs in with its entry in the login keychain, so run `agy` once first | The login keychain, and `agy` itself if it is in `${env:HOME}/.local/bin` |
| Pi | `${sage_eval}`, `[wrap, pi, --, "${which:pi}", --mode, rpc, --no-session]` | `PI_CODING_AGENT_DIR: "{personal}"`, with its `auth.json` and `models-store.json` in `personal` | |
| Vibe | `${sage_eval}`, `[wrap, vibe, --, "${which:vibe-app-server}"]` | `VIBE_HOME: "{personal}"`, with its `config.toml` in `personal` | The login keychain, where it keeps its sign-in |

The login keychain is `${env:HOME}/Library/Keychains/login.keychain-db`. Grant
that one file, read-only, and only to the agents that need it.

`read` has to cover what the agent runs. A tool it can't reach fails oddly: a
cell ends in `error`, or the agent reports `Operation not permitted`. Check the
`stderr` lines in the cell's `trace.jsonl`. A Homebrew install is `/opt/homebrew`;
one from `uv` also needs its file in `${env:HOME}/.local/bin` and
`${env:HOME}/.local/share/uv`. Grant that file, not the folder, which may hold a
`sage` that a cell without one could then run. If the agent is to run `sage`,
grant the folder holding it too.

On stdio, `sagent` tells the Claude CLI to use common Unix tools as available
in BusyBox, because that is what agents have in production. That is only an
instruction: a cell runs on your machine, with whatever tools the sandbox lets it
reach, and the other agents aren't told. To tell them, put it in a preamble.

The example at the top sets up Claude Code. A new config folder has no login, so
the CLI signs in with a token from `claude setup-token`. Keep the token in a
password manager and export it for the run:

```bash
export CLAUDE_CODE_OAUTH_TOKEN=$(op read "op://<vault>/<item>/credential")
```

Only the agents a run starts need their variables set: with `--agent pi`, or
`--first-profile` on an experiment whose first agent is Pi, this token can stay
unset.

`sagent` comes with `sage-eval`: the installer puts it beside it, and so does
CI's download. See [Install](../sage-eval.md#install).

To test a skill, copy it to where the agent looks, as the example does:
`.claude/skills/` for Claude Code, `.agents/skills/` for Codex and Antigravity. Pi takes
`--skill <folder>` in the variant's `args`, and Vibe takes `VIBE_SKILL_PATHS` in
its `env`; those two read the skill from where it is, so grant that folder in
`read`.

Traces from before these wrappers, of `codex exec --json`, `pi --mode json` and
ACP version 1, can still be read by `report`, `sessions` and `reads`.

### What the sandbox allows

The runner approves every permission request once, so the sandbox is what
confines an agent. It runs in [nono](https://nono.sh/), which
starts from nothing and grants what the cell needs. The profile is written to
`sandbox.json` beside the cell's trace:

| | The agent can | The agent cannot |
|---|---|---|
| Read | The system's own folders, its cell, its state folder, what `read` names | Your home folder, the experiment's folder, the run's other cells, and anything else not granted |
| Run, on macOS | The system's programs, what `read` names, and what is in its cell | Any other program in your home folder, such as a `sage` in `~/.local/bin` |
| Write | `work/`, its state folder, the cell's own temporary folder, as `TMPDIR` and for Sage's index, and the shared `/tmp` | Everything else, `knowledge/` included |
| Reach | The hosts in `network`, over HTTP and HTTPS through nono's proxy | Any other host, and any direct connection |
| See in its environment | `HOME`, `PATH` and a few other basics, and the variables the experiment sets | Everything else in the runner's environment, such as `OPENAI_API_KEY` |

So an agent signs in to a subscription rather than being billed by use, unless
the experiment sets a key for it.

`/tmp` stays open because shells need it for here-documents, so cells could in
principle see each other's files there. For the same reason nono can't confine a
run inside `/tmp`, and a cell there fails with an error. Don't
name a parent of the experiment or the run in `read`, or the agent can read the
answer keys. A client that ignores the proxy variables can't connect at all.

nono keeps an audit of each session, with every host allowed or refused:
`nono audit list --path <run folder>`, then `nono audit show <id>`. Files
refused are not in it; on macOS the system log has them.

Without nono on `PATH`, a run with anything to confine stops before it starts,
and says how to install it.

### Running without a sandbox

`sandbox: false` starts the agent directly in its cell. You have to ask for it,
for the whole experiment or per agent or judge, and then nono doesn't need to be
installed:

```yaml
sandbox: false
```

> [!CAUTION]
> The runner still approves every permission request. The agent can read
> everything you can, such as `~/.ssh`, write anywhere you can, and reach any
> host. Use this only for an agent you trust on your own files, or inside a
> throwaway VM or container that already confines it.

The results also mean less:

- The agent can read the answer keys in the experiment, and other cells' answers.
- `knowledge/` is not read-only, so it can change what it is being graded on.
- `read` and `network` have no effect, and the agent sees your whole environment,
  apart from API keys billed by use.

So don't compare these scores with sandboxed ones. What stays is setup, not
protection: the state folders you set still apply, and API keys billed by use
are still withheld.

A run prints a warning when it starts, `results.jsonl` and `plan.json` carry the
`sandbox` of each cell, `report` marks the row `NO SANDBOX`, and the eval grid
shows `no sandbox` in the column's heading.

## Tasks

| Key | Meaning |
|---|---|
| `id` | Unique in the experiment |
| `fixture` | Folder copied into each workspace. Symlinks in it are followed, so the copy holds real files |
| `prompt` | The task. Name the file to write and its exact shape, since the graders read it. Write it as a block (`prompt: \|`), because a `:` in a plain YAML string is an error |
| `graders` | One or more. A cell passes when all of them pass, and its score is their mean |
| `report` | Graders recorded with the cell that neither pass nor score it |
| `drives` | In a workspace of drives, the drive folders the task needs, for the [`drives` table](results.md#the-drives-table). `a\|b` counts either |

## Graders

Graders run on the workspace after the agent stops. `pointer` is a JSON
pointer into `file`, and empty means the whole document.

### `json_equals`

The value equals `expected`. With `unordered: true`, the top-level array's
order does not count.

```yaml
- {type: json_equals, file: answer.json, pointer: /ids, unordered: true, expected: [N-1, N-4]}
```

### `json_one_of`

The value is one of `allowed`. Use it where several answers can be defended.

```yaml
- {type: json_one_of, file: answer.json, pointer: /advice, allowed: [grant, investigate]}
```

### `json_set`

The array against `expected` as sets of strings, ignoring case and surrounding
space. It scores F1, and passes when recall and precision both reach their
minimums and nothing forbidden was named.

```yaml
sets:
  framework: [RULE-1, RULE-2, GUIDE-*]

tasks:
  - id: applicable-rules
    fixture: fixtures/policy
    prompt: |
      Which rules apply? Write answer.json as {"rules": [<ids>]}.
    graders:
      - type: json_set
        file: answer.json
        pointer: /rules
        expected: [RULE-7, RULE-9]
        allowed: ["@framework"]
        forbidden: [RULE-7-2019]
        min_recall: 0.5
        min_precision: 0.5
```

| Key | Default | Meaning |
|---|---|---|
| `expected` | Required | The key. An item `a\|b` is found when either is named |
| `allowed` | None | May be named without counting against precision |
| `forbidden` | None | Naming one fails the grader and scores 0 |
| `min_recall`, `min_precision` | `1.0` | The pass marks. Lower them where judgement has room |
| `refs` | `false` | Items are `DOC#section` references |

`allowed` and `forbidden` take `prefix*` patterns. All three lists take `@name`
for a set from the experiment's `sets`, and a set may name other sets.

With `refs: true`, the part after `#` compares as a heading anchor, so a
heading's text matches its anchor, and a leading drive id such as `wet:` is
dropped. A reference may also give a heading's first words, two or more:
`doc#artikel-9` matches `doc#artikel-9-algemene-criteria`, but `doc#31` does
not match every section of 3.1.

### `shell`

`sh -c run` in the workspace, passing on exit 0. Use it for tasks that change
files rather than answer. It gets the variant's environment, and fails after
two minutes.

```yaml
- type: shell
  run: |
    grep -q '\[\[Onboarding\]\]' notes/meeting.md &&
    ! grep -rq 'Onbaording' notes
```

### `judge`

An agent scores a response against a rubric, for answers that a key cannot
check.

```yaml
judges:
  reviewer:
    command: ${which:sagent}
    read: [/opt/homebrew]
    network: [api.anthropic.com, statsig.anthropic.com, claude.ai, platform.claude.com]
    env:
      CLAUDE_CODE_PATH: ${which:claude}
      CLAUDE_CONFIG_DIR: "{personal}"
      CLAUDE_CODE_DISABLE_AUTO_MEMORY: "1"
      CLAUDE_CODE_TMPDIR: "{tmp}"
      CLAUDE_CODE_OAUTH_TOKEN: ${env:CLAUDE_CODE_OAUTH_TOKEN}
      SAGE_RECOVERY_DIR: "{personal}/sage"
    settings: {model: sonnet}

tasks:
  - id: advice
    fixture: fixtures/policy
    prompt: Prepare the decision from knowledge/ and write it to work/advice.md.
    graders:
      - type: judge
        judge: reviewer
        response: advice.md
        criteria:
          - Names the policy version in force on the date of the decision
          - {text: Weighs the applicant's own network, weight: 2}
        blocking:
          - Grants help on the superseded norm
        pass: 0.75
```

| Grader key | Default | Meaning |
|---|---|---|
| `judge` | Required | A key of `judges` |
| `response` | Required | The file in `work/` to grade |
| `criteria` | Required, one or more | Text, or `{text, weight}` with a positive weight |
| `blocking` | None | Statements the response must not assert |
| `reference` | None | One good answer, not the required wording |
| `guidance` | None | How to read the criteria for this task |
| `pass` | `1.0` | The pass mark for the score |

| `judges` key | Default | Meaning |
|---|---|---|
| `command`, `args`, `env`, `sandbox`, `personal`, `read`, `network` | | As for an agent |
| `meta` | None | Sent as `_meta` on `session/new` |
| `settings` | None | Config options for the session |
| `instructions` | Built in | Your own instructions, in a file |
| `timeout_seconds` | `300` | The judge's own time limit |

The judge works in the sandbox too, in a folder of its own, never in the
cell's `work/` or `knowledge/`. The folder holds `question.md`, `response.md`
and `rubric.json`, and its state sits in the run folder as `personal-judge-<name>`. It writes
`verdict.json`, scoring each criterion 0, 0.5 or 1 with a quote, and finding
each blocking statement `present`, `absent` or `uncertain`. Your own
`instructions` have to ask for this same format:

```json
{
  "criteria": [{"id": "C1", "score": 1, "quote": "…", "reason": "…"}],
  "blocking": [{"id": "B1", "status": "absent", "quote": "", "reason": "…"}]
}
```

The runner computes the grade from those findings. The score is the weighted
mean, and the grader passes at `pass` with no blocking statement present. An
`uncertain` statement does not fail it, but sets `review: true` on the grade. A
missing or malformed verdict fails the grader with an error.

## Overriding from the command line

`sage-eval run` narrows or changes an experiment without editing it:

| Option | Effect |
|---|---|
| `--task ID` | Only these tasks |
| `--variant NAME` | Only these variants |
| `--agent ID` | Only these agents |
| `--set id=v1,v2` | Replaces a row of the experiment's matrix, not an agent's own |
| `--repetitions N` | Replaces the repetitions |
| `--first-profile` | Only the first cell's agent, variant, preamble and settings, once |
| `--dry-run` | Prints the cells without running them |
| `--ui` | Opens the run in Sage as it starts |

`--task`, `--variant`, `--agent` and `--set` can be repeated.
