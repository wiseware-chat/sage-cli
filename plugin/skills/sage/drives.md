# Sage wikis: the format

A wiki is a folder with `.sage/wiki.yaml`. Its records are Markdown files
whose YAML frontmatter is the data; everything under `.sage/` declares what
records there are, where they go and what must hold. Every declaration file
is Markdown: only its frontmatter between `---` lines is read, the body is
documentation for people. **Unknown or misspelled keys are ignored silently**,
so a declaration that "does nothing" usually has a key in the wrong place; the
grammar below is exact.

```
.sage/wiki.yaml      name, id, workspace, ignore, constants, validity
.sage/wiki.md        summary and keywords (frontmatter)
.sage/types/<type>/   type.md, schema.json, template.md
.sage/folders/*.md    where records of a kind are filed
.sage/rules/*.md      what must hold, as findings of `sage check`
.sage/queries/*.md    named tables (`sage query`, `![[query/name]]`)
.sage/relations/*.md  named record sets that rules and queries reuse
.sage/lenses/*.md     notes the editor's sidebar keeps lit (query grammar)
guide.md              at the wiki root: how the wiki is worked
```

Hidden folders, `dist/`, `target/`, `node_modules/` and `vendor/` are not
indexed. Wikis do not nest. After any change to `.sage/`, run `sage check`:
every problem in a declaration is a `definition` error.

## wiki.yaml

All keys are optional; an empty file makes a wiki. An older wiki has
`drive.yaml` and `drive.md` instead, with the same keys: leave them as they
are unless the user asks to rename them, and then rename, never keep both.

```yaml
name: Tickets                  # display name; default the folder name
id: tickets                    # how other wikis link here: [[tickets:TKT-001]]
workspace: [../shared]         # more folders whose wikis this wiki's links reach
ignore: [drafts/, "*.tmp"]     # left out of search, MCP and the site; gitignore-style; `!path` takes one back
constants: {terminal: [done, declined]}   # read in CEL as constants.terminal
validity: {from: valid_from, to: valid_to} # keys --on DATE reads; inclusive, missing = open
```

Wikis beside each other in one parent folder form a workspace already;
`workspace` adds others, one way only.

## wiki.md and guide.md

```markdown
---
summary: Work tickets and milestones for the gate project.
keywords: [tickets, issues, roadmap]
---
```

`sage wikis` shows the summary, so an agent can pick the wiki without
opening it. Without one, the first paragraph of `guide.md`, `home.md` or
`README.md` serves. `guide.md` at the wiki root is printed in full by
`sage wiki` as the wiki's working instructions; write one for any wiki
others will work in.

## Types: `.sage/types/<type>/`

The folder name is the type. A record belongs to it by `type: <type>` in its
frontmatter. A record without a string `type` skips every schema, id,
filename, reference and placement check, so put `type` in `required`.

**type.md**

```markdown
---
title: Ticket
prefix: TKT            # ids are TKT-001, TKT-002 …; the dash is added
padding: 3             # digits, default 3
filename: "{id}-{slug}.md"   # {slug} is the title, lowercased and dashed
derived:
  closed: r.status in constants.terminal   # r.closed in rules and queries
---
What a ticket is, for people.
```

Without `prefix`, `sage new` uses the title's slug as the id. `check`
enforces `filename` only when declared; `{id}` must match exactly, with its
case.

**schema.json** is JSON Schema (draft 2020-12), checked against the whole
frontmatter, `type` and `id` included. Two Sage keys:

- `"recordRef": "<type>"` on a property, or on `items` of a list: the value
  must name a record of that type. Write the value as the bare id
  (`milestone: MS-001`, `depends_on: [TKT-002]`) or as a quoted link
  (`milestone: "[[MS-001]]"`). Unquoted `[[x]]` is a YAML list, not a link.
  Prefer ids: rules and relations resolve ids, aliases, stems and paths, never
  titles.
- `"x-sage-show": false` hides a long field's value in `show --text`.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["type", "id", "title", "status"],
  "properties": {
    "type": {"const": "ticket"},
    "id": {"type": "string"},
    "title": {"type": "string"},
    "status": {"enum": ["open", "done", "declined"]},
    "priority": {"type": "integer", "minimum": 1, "maximum": 3},
    "milestone": {"type": "string", "recordRef": "milestone"},
    "depends_on": {"type": "array", "items": {"type": "string", "recordRef": "ticket"}}
  }
}
```

**template.md** is what `sage new` writes, with `{{id}}`, `{{title}}`,
`{{type}}` and `{{today}}` filled in; `--set key=value` overrides fields.

```markdown
---
type: {{type}}
id: "{{id}}"
title: "{{title}}"
status: open
opened: {{today}}
---
# {{title}}
```

## Folders: `.sage/folders/*.md`

```markdown
---
path: tickets
order: 10                    # lower is tried first
match: r.type == "ticket"    # CEL; the first matching folder takes the record
facets:                      # one subfolder per value, in order
  - field: status
    match: value in ["done", "declined"]
---
```

An open ticket belongs in `tickets/`, a done one in `tickets/done/`. The record
must sit exactly in that folder, not below it: when a facet field changes,
move the file, or `check` reports `placement`. A folder needs `path` or
`layout`: `layout: customers/{r.customer}` computes the path from fields.
**A folder without `match` takes every record**; give each folder a `match`.
`records: false` makes a folder take none.

## Rules: `.sage/rules/*.md`

```markdown
---
for: {type: ticket, where: '!r.closed'}
when: {none: {type: milestone, outgoing: milestone}}
message: an open ticket belongs to no milestone
severity: warn          # error (default) | warn | info
---
```

A rule reports each record that `for` selects and `when` holds for: write
`for`/`when` to describe the **problem**, and `message` to say what is wrong.
Without `when`, every selected record is reported. The file stem is the rule's
name in findings. `message` is required.
**`type` and `where` go under `for:`**; a top-level `where` is ignored and
the rule then fires on every document.

`when` is a frame, a test about other records:

- `exists`, `none`: a matching record is there or not; `count`, whose leaf
  carries `at_least` and/or `at_most`; `not`, `all`, `any` (a list is `all`).
- A leaf: `type`, `where` (CEL over the other record, also called `r`), and
  either `outgoing: field` (this record's field names it) or `incoming: field`
  (its field names this record); `closure: true` follows the field
  transitively; `relation: name` limits it to a relation's records.

```yaml
# a milestone with more than ten open tickets
when: {count: {type: ticket, incoming: milestone, where: r.status == "open", at_least: 11}}
```

## Queries: `.sage/queries/*.md`

```markdown
---
name: Open tickets
summary: Tickets nobody has finished
for: {type: ticket, where: r.status == "open"}
order_by: [-priority, id]        # - sorts descending
presentation:
  columns: [id, title, priority, milestone]
  labels: {priority: P}
  empty: nothing open
---
```

Same `for` and `when` as rules; no top-level `where`, `sort` or `fields`.
Columns are top-level frontmatter keys (lowercase), plus `path` and `title`;
`order_by` sorts only by a shown column, `id` or `path`. Run it with
`sage query open`, or embed it in a page as a table:
`![[query/open]]`, `![[query/open?milestone=MS-001]]`.

A filter value may take `{…}` from the page the embed is written in: CEL
over that page's frontmatter as `r` (with its `path`) and `now`. On a
milestone, `![[query/open?milestone={r.id}]]` lists its own tickets; on a
person's page, `![[query/board?assignee={r.id}]]` is their board. Put the
line in a type's `template.md` and every new record of the type has it.
A page without the value shows no rows, and the render reports it.

`kind: board` renders the embed as a board of cards instead: each row a
card titled by its `title` (else `id`), linking to the record, with the
other columns below it. `lanes` divides the cards left to right, and the
optional `swimlanes` top to bottom, in one of three ways:

```yaml
presentation:
  kind: board
  columns: [id, title, assignee]
  lanes: {field: status, order: [todo, doing, review, done]}
  labels: {todo: To do, "": No status}
  swimlanes:
    - {name: Overdue, where: 'has(r.due) && r.due < now'}
    - {name: Urgent, where: 'r.priority == 1'}
    - {name: Other}
```

- `lanes: status`: a lane per value of the field, in natural order.
- `{field: status, order: [...]}`: the listed values first, in that order and
  shown even when empty, then any other values. `field` as in a folder's
  `facets`.
- A list of `{name, where}`: the query's own CEL, compiled with it, so the
  same subset and null rules hold and one that does not translate is a
  `definition` finding. A card sits in the first lane whose `where` holds;
  a lane without `where` takes the rest, and a card no lane takes is left
  off the board.

By a field, values compare the way links resolve, as embed filters do:
`[[MS-001]]` and `ms-001` share a lane, headed `MS-001`. A field that lists
values puts the card in each value's lane, and the cards without a value
get a last lane, `no <field>` unless `labels` names `""`. `labels` also
names the lanes by value. A board follows `order_by` within each lane, and
`sage serve` redraws it when a record changes.

A card shows its `title` (else `id`) as a link to the record, and the other
columns on one line. `card` names its parts instead, each a field (or
`title`, `id`, `path`), with `labels` naming them:

```yaml
  card:
    title: title                  # the heading; `title` unless named
    badges: [priority, status]    # a pill per value, `labels` as a prefix
    text: body                    # a few lines of prose: a field, or `body`
    fields: [assignee, milestone] # lines of `name value`
```

`text: body` is the first paragraph of the record's text, past headings,
lists and embeds, with its links as their labels; a card cuts it to three
lines. A badge carries `data-field` and `data-value`, for a wiki's own style. In
a card and in a query's table, values show as in a record's properties:
wikilinks, and the bare values of a `recordRef` field, link to their records.

A board offers quick filters above its lanes: a chip per value of its
`filters` fields (`filters: [tags, priority]`; `tags` when not given, `[]`
for none). A field `labels` names reads like its badges (`P 1`); the others
stand under the field's name. `{field: tags, values: [frontend, backend]}`
offers those values first, in that order and shown when no card holds
them, and the others behind a `…` chip. A reader toggles chips on and off; with none
on, every card shows. Chips of one field show the cards holding any of
their values, chips of different fields narrow each other, and the lane
counts follow. The choice lasts for the browser tab, through `sage serve`'s
reloads.

A whole board, for tickets with `status`, `priority`, `assignee`, `due` and
`milestone`:

```markdown
---
summary: Tickets by status, overdue and urgent first
for: {type: ticket, where: r.status != "archived"}
order_by: [priority, id]
presentation:
  kind: board
  columns: [id, title, assignee, priority, status]
  lanes: {field: status, order: [todo, doing, review, done]}
  labels: {todo: To do, doing: In progress, priority: P, assignee: Owner}
  swimlanes:
    - {name: Overdue, where: 'has(r.due) && r.due < now && r.status != "done"'}
    - {name: Urgent, where: 'r.priority == 1'}
    - {name: Everything else}
  card: {badges: [priority], text: body, fields: [assignee, milestone, due]}
---
```

saved as `.sage/queries/board.md`, and a page that shows it, anywhere in the
wiki (`boards/tickets.md`):

```markdown
# Tickets

![[query/board]]
```

A board per person: `![[query/board?assignee={r.id}]]` in the person type's
`template.md`, or written on each person's page. A milestone's own board:
`![[query/board?milestone={r.id}]]`.

`columns` still decides what `sage query board` prints and what `order_by`
can sort by; `card` decides what the board shows. Only the HTML site draws
boards: `sage serve` (redrawn as records change) and `sage render --html`.
`sage query` prints the rows as a table, and plain `sage render` leaves the
board as HTML in its Markdown. In the site a page with a board spans the
window, swimlanes fold, and a card opens the record in a dialog whose
address is the page's with the record's id, `boards/tickets#T-12`. Moving a
card is changing the record's field.

## Relations: `.sage/relations/*.md`

```markdown
---
for: {type: ticket, where: r.status == "open"}
reach: {type: ticket, outgoing: depends_on, closure: true, where: '!r.closed'}
---
```

A named set (`for: {relation: blocked}` or a leaf's `relation: blocked`). The
id, the file stem, takes letters, digits and `_` only.

## Logic: `.sage/logic/*.md`

The wiki's Prolog, which `sage reason` and `sage check --logic` run
(SWI-Prolog). Each file's ```` ```prolog ```` blocks are loaded together, in
file-name order. With frontmatter, a file is an operation named after it:

```markdown
---
summary: "what a change request alters"
goal: "change(Change, From, To)"
params: [Change]
---
```

`sage reason diff CR-7` binds `Change` to `'CR-7'` and prints every answer.
A check adds `check: error | warn | info`, takes no params, and binds
`Finding` to a `Key-Value` list: `message` (required), `sources` (record
ids; the first gives the path), `line`, `kind`, `counterexample`, `question`.
A file without frontmatter is library code.

Facts from the index: `record(Id, Type)`, `field(Id, Key, Value)`,
`link(From, To)`, `located(Id, Path)`, and `record_clause(Id, Line, Clause)`
for each clause written in a record's ```` ```prolog ```` block.
`consult_records([Id, ...])` makes those records' clauses run, and only
those; a requirement's translation belongs in its record, next to its prose.

- Loaded already: lists, apply, pairs, assoc, ordsets, error, clpfd (`#>`,
  `in`, `label`), dif, aggregate, yall, solution_sequences.
  `:- use_module(library(L))` also loads clpb, ugraphs, rbtrees, nb_set,
  occurs, terms, dcg/basics and dcg/high_order, and nothing else.
- Refused: files, processes, the OS, flags, operators, module calls
  (`m:goal`) and the loader. A refused or unparsable clause is a
  `logic-load` finding at its line; the rest still loads.
- `\+` is sound only on ground goals: generate first, then negate.
- Prolog runs in order: a rule that recurses (approve in rank order) tests
  its order before the recursive call, or it loops; `--fuel` stops it.
- `//` is integer division; `-->` grammar rules work.
- Facts are ground: `field(Id, amount, A), A #> 25` reads a number, a
  string field is an atom.

`sage reason --list` lists the operations, `sage facts --record ID` shows
what Prolog sees of a record.

## CEL

Rules, queries and relations compile CEL to SQL over the index; folders run
it directly. Variables: `r` (the frontmatter; keys are case-sensitive),
`now` (today, `YYYY-MM-DD`) and `constants`.

Works: `== != < <= > >=`, `&& || !`, `? :`, `+ - * / %`, `in` a list,
`has(r.x)`, `size()`, `.startsWith() .endsWith() .contains()` (case-sensitive),
`.lowerAscii() .upperAscii() .trim()`, `.exists(x, p)`, `.all(x, p)`,
`date()`, `timestamp()`, `duration("72h")`, `int() double() string()`, and
date arithmetic such as `now - r.updated > duration("72h")`.

Not available: `matches()`, `map`, `filter`, `exists_one`, map literals,
comparing lists with `==`. Such an expression is a `definition` finding, never
silently true.

Dates stay `YYYY-MM-DD` strings and compare as strings. A missing field is
null and matches no comparison: `r.priority > 2` is false without a
priority, and so is `!(r.priority > 2)`; test `has(r.priority)` first when it
matters.

## Links

- `[[Name]]`, `[[folder/Name]]`, `[[Name#Heading]]`, `[[Name|label]]`;
  a name is a path, file stem, id, alias or title.
- `![[Name]]` and `![[Name#Heading]]` embed a page or a section.
- `[[wiki-id:Name#Heading]]` links into another wiki of the workspace,
  by the id `sage wiki` lists for it.
- Anchors are GitHub-style: `## Fix the login` is `#fix-the-login`.
- In frontmatter, a quoted `"[[X]]"` is a link; a bare id in a `recordRef`
  field is a reference too.

## What `sage check` reports

| Finding | Means |
|---|---|
| `definition` | a declaration in `.sage/` is broken |
| `schema` | a record breaks its type's schema |
| `ref-dangling` | a `recordRef` names nothing, or a record of another type |
| `id-mismatch` | the id lacks the type's prefix |
| `filename-mismatch` | the file name breaks the type's `filename` |
| `placement` | the record belongs in another folder (`check` names it) |
| `catalog` | a `type` the wiki does not declare |
| `duplicate-id` | two records share an id |
| `broken-link`, `broken-anchor` | a link or `#heading` resolves to nothing |
| `embed-dangling`, `embed-cycle`, `embed-invalid` | an embed or query embed fails |
| `orphan`, `outside-index` | information only |
| a rule's name | that rule, at its severity |
| `logic:NAME`, `logic-load` | with `--logic`: a logic check's answers; wiki code that did not load |

## Working a wiki

1. `sage wiki`, and read `guide.md` if it prints one.
2. New record: `sage new <type> "Title" --set key=value`. It picks the id,
   folder and file name and lists what is still missing. Prefer it to
   writing the file by hand.
3. Edit records in place; keep `type` and `id`; move the file when `check`
   says `placement`.
4. Changing `.sage/`: edit one declaration, then `sage check`. A new type
   needs `type.md` and, for checked fields, `schema.json`; give it a folder
   with a `match`.
5. `sage check` until no errors remain; report the warnings you left.
