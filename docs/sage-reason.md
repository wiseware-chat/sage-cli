# sage-reason

`sage-reason` runs Prolog over a drive. It answers questions that a search
or a query cannot: whether two requirements contradict each other, what a
policy decides for a given case, which cases no rule decides, which tests a
change request breaks. It reasons over the records themselves, so the logic
always matches the notes; there is no second knowledge base to keep in step.

You use it through `sage`, with three commands:

| Command | What it does |
|---|---|
| `sage reason GOAL` | answers a Prolog goal over the drive |
| `sage reason NAME ARGS` | runs one of the drive's operations |
| `sage check --logic` | adds the drive's logic checks to the gate |
| `sage facts` | shows what Prolog sees of the drive |

`sage` hands these commands to `sage-reason`, the binary beside it. Do not
call `sage-reason` yourself; `sage` refreshes the index first and merges
logic findings with the rest of `sage check`.

## Install

`sage-reason` comes with the Prolog engine it runs, as one archive of about
4 MB, so there is nothing else to install.

- **The installer** adds it with `sage`, into `~/.local/lib/sage/reason`,
  linked as `~/.local/bin/sage-reason`:

  ```sh
  curl -fsSL https://raw.githubusercontent.com/wiseware-chat/sage-cli/main/install.sh | sh
  ```

  `SAGE_NO_REASON=1` skips it; running the installer again without it adds
  it.
- **The Claude plugin** fetches it the first time your agent runs one of the
  commands above, into `~/.cache/sage/plugin`, and checks its SHA-256.
- **By hand**, from the [release](https://github.com/wiseware-chat/sage-cli/releases/tag/v0.2.0-cdb90e3): unpack
  `sage-reason-<os>-<arch>.tar.gz` (`darwin-arm64`, `linux-amd64` or
  `linux-arm64`) into a folder of its own and link the `sage-reason` in it
  beside `sage`, or set `SAGE_REASON` to it. Keep the folder whole:
  `sage-reason` runs the engine beside it.

  ```sh
  base=https://github.com/wiseware-chat/sage-cli/releases/download/v0.2.0-cdb90e3
  curl -fsSL -O "$base/sage-reason-darwin-arm64.tar.gz" -O "$base/SHA256SUMS"
  shasum -a 256 -c SHA256SUMS --ignore-missing
  mkdir -p ~/.local/lib/sage/reason && tar -xzf sage-reason-darwin-arm64.tar.gz -C ~/.local/lib/sage/reason
  ln -sf ~/.local/lib/sage/reason/sage-reason ~/.local/bin/sage-reason
  ```

When it is missing, `sage reason` exits 2 and says where to get it.

## Asking

Every record in the drive becomes facts:

| Fact | What it holds |
|---|---|
| `record(Id, Type)` | every document: its frontmatter `id`, else its file name |
| `field(Id, Key, Value)` | each other frontmatter key; strings as atoms, lists as lists |
| `link(From, To)` | a link written in `From` that resolves to `To` |
| `located(Id, Path)` | the record's file |
| `record_clause(Id, Line, Clause)` | each clause of the record's ```` ```prolog ```` blocks |

```sh
sage reason 'record(Id, requirement), field(Id, status, draft)' --text
sage reason 'field(Id, amount, A), A > 100' --text
sage facts --record R7 --text      # what Prolog sees of one record
```

Each answer binds the goal's variables. Numbers stay exact, however large.

## The drive's logic

A drive's logic lives in `.sage/logic/*.md`: the Prolog in each file's
```` ```prolog ```` blocks, loaded together with the facts. A file whose
frontmatter has a `goal` is an operation named after the file:

````markdown
---
summary: "what a change request alters"
goal: "change(Change, From, To)"
params: [Change]
---

# Diff

```prolog
change(Change, From, To) :- ...
```
````

```sh
sage drive --text                  # lists the operations with their summaries
sage reason diff CR-7 --text       # binds Change to 'CR-7' and prints every answer
```

With `check: error`, `warn` or `info`, an operation that takes no params is
also a check of `sage check --logic`. Its goal binds `Finding` to a list of
`Key-Value` pairs: `message` (required), `sources` (the records it is about),
`line`, `kind`, `counterexample` and `question`.

````markdown
---
summary: "approved requirements that no test links to"
goal: "untested(Finding)"
check: warn
---

```prolog
untested([message-M, sources-[R]]) :-
    record(R, requirement), field(R, status, approved),
    \+ ( record(T, test), link(T, R) ),
    format(atom(M), "~w has no test that links to it", [R]).
```
````

```sh
sage check --logic --text
```

A requirement can carry its own translation into Prolog in a
```` ```prolog ```` block next to its prose. Those clauses are data until the
logic loads them with `consult_records([Id, ...])`, so the logic decides which
records belong together, such as the requirements of one version of a spec.

Prolog's own constraint solving (`clpfd`, with `#>`, `in` and `label`) is
loaded, so a check can search every case at once and report the smallest
one where two rules disagree.

## Limits and safety

- `--limit N` (50) answers or `--all`.
- `--fuel N` stops a query after N inferences (2e9), `--timeout SECONDS`
  (120) after that much time, and `--stack-limit SIZE` (2g) caps its memory.
  A rule that recurses forever is stopped, not left running.
- Drive code is read one clause at a time. A clause that does not parse, or
  that reaches for files, processes, the OS or the loader, is a `logic-load`
  finding at its line, and the rest still loads.
- That refusal guards against mistakes, not against someone writing hostile
  logic. The boundary is [nono](https://nono.sh): when it is installed,
  Prolog runs in its sandbox, without network access and with write access
  only to a scratch folder that is removed afterwards. Install nono before
  running logic from a drive you did not write.

`sage reason --help` lists every option.
