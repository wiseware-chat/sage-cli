# Reading a run

A run writes everything to `runs/<name>-<unix time>/` in the current folder,
or below the folder the experiment's `runs` key names:

```
runs/skill-check-1793643078/
  experiment.yaml        the experiment, with its paths filled in and ${env:...} as written
  plan.json              the cells, written before the first starts
  results.jsonl          one line per finished cell
  results.first.jsonl    the original grades, once regraded
  sessions.json          the cells' tool calls as actions, for the eval grid
  personal-<agent>/      the agent's state for the run: login, sessions, logs
  warm-<agent>/          the agent started once before the first cell, no prompt sent
  <cell>/
    trace.jsonl          every line the agent sent or received
    sandbox.json         the sandbox's settings for the cell
    tmp/                 the cell's temporary folder
    workspace/           where the agent started
      knowledge/         the copy of the fixture, read-only to the agent
      work/              what the agent wrote, which is what gets graded
      personal           a link to the agent's state
      judge.0/           a judge's folder and trace, by the grader's position
      judge.report.0/    the same for a `report` grader
```

The traces and workspaces are the evidence. `report` reads its metrics from
the traces again rather than trusting the stored copy, and `regrade` grades the
workspaces again, so neither needs the agent.

## Cell status

| Status | Meaning | Graded |
|---|---|---|
| `passed` | The agent finished and every grader passed | Yes |
| `failed` | The agent finished and a grader failed | Yes |
| `timeout` | The time limit passed | Yes, but the status stays |
| `error` | The agent could not run or exited nonzero, or the fixture could not be copied | Yes, unless the fixture could not be copied, and the status stays |
| `unsupported` | The agent does not offer a requested config value | No |

So a cell that timed out can still have a score from what it had written so
far, but it never counts as passed.

Each line of `results.jsonl` carries the dimensions (`cell`, `agent`,
`variant`, `preamble`, `requested`, `task`, `repetition`), its `sandbox`, what the agent
`resolved` the settings to, `status`, `score`, `duration_ms`, `grades`, and
`metrics`, plus `reported` and `drives` where the task has them.

## `report`

A run prints this table when it ends, and `sage-eval report <run>` prints it
again. Each row is one configuration: agent, variant, preamble and settings,
with the settings as the agent resolved them.

| Column | Meaning |
|---|---|
| `pass` | Cells passed, out of the configuration's cells |
| `score` | Mean score, 0 to 100 |
| `secs` | Mean duration |
| `turns` | Mean model turns: one per round of tool calls, plus the closing answer |
| `tools` | Mean tool calls |
| `sage` | Mean tool calls with `sage` as a word of the shell command |
| `out-KB` | Mean tool output, in thousands of bytes |
| `max-KB` | Mean of each cell's largest single tool output |
| `orient%` | Share of tool output spent orienting: listings, `sage drive`, the guide |
| `sage%` | Share of tool output from commands that run `sage`. A command that also runs `cat` counts whole |
| `tokens-k` | Mean total tokens, in thousands |
| `cost$` | Total cost where the agent reports it, else `n/a` |

Below the table, every cell that did not pass is listed with its status and
error.

### The `drives` table

Tasks with a `drives` list get a second table, for whether the agent found the
right drive in a workspace:

| Column | Meaning |
|---|---|
| `found` | Cells that opened every drive the task needs |
| `wrong` | Mean number of other drives opened |
| `before` | Mean tool calls before the first on a needed drive |
| `needed%`, `other%`, `wkspc%` | Where tool output came from: needed drives, other drives, or the workspace as a whole |

A drive is a folder with `.sage/` or `.wisedrive/`, up to four levels below the
workspace. A call opens a drive when its command, file or search path names it,
or when it runs there after a `cd`.

## `regrade`

After changing a task's graders, grade the same work again without paying for
the agents:

```bash
sage-eval regrade experiment.yaml runs/skill-check-1793643078
```

The first regrade copies the original grades to `results.first.jsonl`, and
every regrade starts from that file. Things to know:

- Only `passed` and `failed` cells are graded again. A `timeout` or `error`
  keeps its record.
- Tasks are matched by `id` in the experiment you name, so a renamed task keeps
  its old grades.
- `judge` graders run again, and so cost what they cost the first time.
- `shell` graders see only the variant's `env`, not the agent's as in a run.
- It leaves `sessions.json` behind the new grades. Run `sage-eval sessions`
  on the run before opening it in Sage.

## `reads`

Whether an answer read what it cites. For one or more runs of an experiment,
each citation is classed by how the agent came by it, so a right answer from
a section it never opened can be told from one it read:

```bash
sage-eval reads experiment.yaml runs/skill-check-1793643078
```

A citation is an item of an array that a `json_set` grader checks, where
`DOC#section` names a section and anything else a whole document.

| Class | Meaning |
|---|---|
| `read` | At least half of the section reached the agent |
| `partial` | Some of it did |
| `bulk read`, `bulk partial` | The same, from one output over 50 KB, which the agent's harness has likely shortened |
| `listed` | A whole document whose id came back as a row of `sage query` or `sage find` |
| `glimpsed` | A matched line from `rg`, `grep` or a `sage find` hit |
| `unread` | None of the above |
| `unresolved` | The citation names nothing in the fixture |

To know which text a `sage show` call returned, `reads` replays it read-only
against the fixture, so it needs a `sage` binary: `--sage PATH`, or by default
the first on a variant's `PATH`. Use one from the same version as the run. It
prints how many calls replayed to nothing, which usually means another CLI
version's commands.

It prints the classes per configuration and field, then the pass rate of
answers whose every citation was read, listed or partly read against the rest.
It writes these to `--out`, by default the first run's folder:

| File | Holds |
|---|---|
| `reads.json` | Every answer with its citations |
| `reads-answers.csv` | One row per citation |
| `reads-sections.csv` | Per configuration and section: how often it was read, cited, and either in failed answers |

## The eval grid

The Sage app shows a run as a grid, with a row per task and a column per agent profile.
Each cell is a strip of its session's actions, so session lengths compare
across a row. To open a run:

- start the runner with `--ui` to watch it live, which needs `sage-app` on
  your `PATH`;
- run `sage-app runs/<run>`; or
- pick it under **Eval Runs** in the palette, which lists up to 30 runs found
  near the open folder, newest first.

Pointing at an action lights the same action in every session, and an action
that read a record the row's sessions share takes that record's colour. The
records a task expects come first and carry a mark. Clicking a cell zooms in
to its calls and their output, the sources it read and cited, and any judge's
criteria; the arrow keys step between cells, and Escape leaves the run.

During a run, running cells pulse and grow, and waiting cells show as outlines.

## Checking from Sage

To see that an experiment stays green after you edit the content, start it from
Sage: pick **Run** and the experiment's name in the palette, which lists the
experiments in `experiments/` or `eval/experiments/` at or above the open folder.
Sage says how many sessions it will spend, then runs the experiment's first
profile once, so put the agent you want to check on first.

The run has Sage's environment and what your login shell adds. A variable the
agent needs, such as `CLAUDE_CODE_OAUTH_TOKEN`, has to be in one of them: export
it in the shell you start Sage from, as an app opened from the Finder has only
what the login shell sets. Sage says which one is missing.

The run shows in the engine panel under the page: the eval grid's cells for that
profile, a row per task, with what is not green on top. **Eval Run** and **Engine
Terminal**, in the View menu and the palette, choose between these cells and what
the runner prints. **Stop Eval Run** in the palette, or quitting Sage, ends the
run and its agents. Clicking a row opens the whole run in the grid.

### `sessions.json`

The grid reads `sessions.json`, which the runner rewrites every two seconds
during a run and replaces whole, so a reader never sees half of it. If it is
missing or older than the results, write it with `sage-eval sessions <run>`.

Each tool call becomes actions, each a kind on a target, so the same action can
be recognised across tools:

| Kind | What it did | Target |
|---|---|---|
| `orient` | Listed the workspace, read a drive's declarations, ran `sage drive` | A drive, or `workspace` |
| `search` | `grep`, `sage find`, `sage query` | `scope?words`, with the query's words sorted |
| `read` | Read a record's text, by any route | `drive:id`, its file name in the drive |
| `link` | `sage links` | The record |
| `answer` | Wrote the response | The file name |

Records resolve against the first started cell's workspace, standing for every
cell's. A session on another fixture, such as a variant's `fixtures`, may
resolve less. Cited records come from the first `json_set` grader of the task,
so a task without one shows none.
