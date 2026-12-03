# The `sage` command line

`sage` answers questions about a folder of Markdown
from an index of every file in it: full-text search over heading
sections, the link graph, frontmatter fields, and, in a wiki, the record
types, rules and queries its `.sage/` folder declares. Sage's wiki worker
calls the same library; the command line is for agents and scripts.

Output is one JSON object on stdout; `--text` prints it for people.
`sage --help` lists every command and option; this page explains how they
fit together. `sage --version` prints the version and the commit it was built
from.

## Where it looks

- **The wiki.** `--wiki ID` names a wiki of the current workspace by
  its id (`--wiki pw`), from the workspace's folder or any folder inside
  one of its wikis, so a call names its wiki wherever the shell is.
  `--wiki DIR` (or `--root DIR`) names a folder; a folder of that name wins
  over an id. Without either, the nearest folder up from the current one
  with `.sage/`, `.wisedrive/` or `.obsidian/`, else the current folder.
- **The index.** One SQLite database per root in the user cache directory
  (`~/Library/Caches/sage-index` on macOS, `~/.cache/sage-index` on Linux),
  shared with the app. `SAGE_INDEX_CACHE` moves the folder; `--db FILE`
  names the file.
- **Refresh.** Every command first brings the index up to date with the
  files, rereading only what changed; `--no-refresh` queries it as it is.
  `drives` reads no index at all.
- **What is indexed.** Every `.md` file under the root, except in hidden
  folders, `target`, `node_modules`, `vendor` and a wiki's `dist/`.

## A session

An agent in a folder that holds several wikis starts with the list,
picks a wiki, and names it by its id in every call:

```sh
sage wikis --text                      # which wikis, and what each is for
sage find 'gebruikelijke hulp' --workspace --text   # or search them all at once
sage wiki --wiki wmo-maasgouw --text   # types, fields, queries, rules, guide
sage find 'gebruikelijke hulp' --type overweging --wiki wmo-maasgouw --text
sage query geldend --on 2026-06-15 --wiki wmo-maasgouw --text # on the date of the case
sage show BR-3.1-gebruikelijke-hulp --rendered --wiki wmo-maasgouw --text
sage check --wiki wmo-maasgouw --text   # after editing records
```

Read sections, not whole documents: `find` and `show` give each
section's heading, anchor, lines and size, and `show 'DOC#section'`
returns that section alone.

## Wikis

A wiki is a folder with `.sage/wiki.yaml`, or a WiseDrive drive with
`.wisedrive/drive.yaml`. A wiki holds no other wiki.

A wiki was called a drive, and drives made before still work as they are:
`.sage/drive.yaml` and `drive.md` are read where there is no `wiki.yaml` or
`wiki.md`, with the same keys. With both, the older file is left out, and
`check` says so.
The commands `drive` and `drives`, `--drive`, `--drives` and `SAGE_DRIVES`
still work. In JSON output, SQL, the MCP tools and their arguments the name
stays `drive`, so nothing that reads them has to change.

```yaml
# .sage/wiki.yaml
name: Wmo huishoudelijke ondersteuning Maasgouw   # else the folder name
id: wmo-maasgouw                                  # else the name as a slug
validity: {from: geldig_van, to: geldig_tot}      # what --on judges by
constants: {max_minuten: 300}                     # constants.<name> in CEL
ignore: [drafts/]                                 # gitignore-style, left out of the index
```

`.sage/wiki.md` says what the wiki is for, so that an agent can choose
between wikis without opening them:

```markdown
---
summary: "Regelgeving, beleid, normtijden en jurisprudentie voor hulp bij het huishouden (Wmo 2015) in de gemeente Maasgouw."
keywords: [Wmo, huishoudelijke hulp, HbH, maatwerkvoorziening]
---
Free text for people.
```

Without a `wiki.md`, the summary is the first paragraph of the wiki's
`guide.md`, `home.md` or `README.md`, the first that has one.

Each wiki keeps its own index. The wikis in one folder form a
workspace, and name each other by id: `[[beta:notes/coast#cliffs]]` in a
wiki links into wiki `beta`, resolved against that wiki's index.

The rest of `.sage/` declares record types (`types/<type>/schema.json`,
`type.md`, `template.md`), folders, rules, queries and relations, each a
Markdown file whose frontmatter is the declaration. A property in a
type's schema marked `"x-sage-show": false` is named but not printed in
`show --text`; mark only bulk a reader never needs to judge a record.
Outside a wiki every folder of Markdown is still indexed, searched and
checked for links.

## Commands

### `wikis [DIR]`

Every wiki at or below DIR (default: the current folder, or `--wiki`):
its folder, name, id, summary, keywords, record types, and how many
documents and roughly how many tokens it holds. Inside a wiki, that
wiki alone. Wikis under `testdata/`, `fixtures/` or `runs/` folders are left out.
Folders are given relative to the current folder; `--wiki ID` names
a wiki by the id listed. `wiki` in a folder that holds wikis but is none prints this
list too.

### `wiki`

The starting point inside a wiki: the root and its summary, the index
(database file, documents, links, unresolved links), each record type
with its count, id prefix, filename pattern, folder and required fields
(JSON type, allowed values, the type a `recordRef` names), the names of
its optional fields, the named queries, the rules with their severity, and
the most used tags, the wikis of its workspace with their ids, and
the wiki's `guide.md`, which says how the wiki is meant to be worked,
or a line saying it has none.
`--type TYPE` gives every field of those types, their
queries with their columns and the rules that hold for them with their
messages.

### `find [TEXT]`

Documents as rows of their frontmatter. With TEXT, rows are ranked by
full-text search over heading sections, each with the heading, line and
snippet of its best section. TEXT reads as a web search: words match a
section that holds any of them, and a word of four or more letters also
matches the words it begins (`fiets` finds `fietsen`), the word itself
ranking above them where all else is equal. Sections rank first by how many
of the words they hold (each row's `matched`), then by BM25, so adding
synonyms widens a search without burying the sections that hold more of
it. There is no other stemming. `"a phrase"` and `+word` must occur (a
quoted `"word"` as that word only), `-word` must not, `prefix*` matches the
start of any word, also a short one, and
`heading:word` (or `body:`, `tags:`) searches one column. A query using
FTS5's own `AND`, `NOT` or `NEAR(a b, 5)` runs as written; `--per-doc N` gives more
sections, `--literal` reads TEXT as plain words, and `--workspace`
searches every wiki of the workspace, each row adding the wiki's id and
a `ref` that `show` takes. With `--text`, a search that matches no
section says so.

- Filters: `--type`, `--where EXPR` (repeatable), `--path PREFIX` (in a
  folder of several wikis, a wiki's folder), `--tag`, `--on DATE`.
- Columns: `--fields a,b,c` (frontmatter keys, or `id`, `title`, `path`,
  `drive`, `tags`); with `--type` the default is `id`, `title` and the
  type's required fields. `--with-refs KEY` adds the title of the record
  KEY names.
- Without TEXT: `--refs-from KEY` counts the records naming each row in
  KEY (`--refs-where` narrows them), `--sort KEY [--desc]`, and
  `--count-by a,b` counts rows per value combination instead.
- `--limit N` (50) or `--all`.

### `show DOC...`

Title, frontmatter fields with their lines, tags, the outline with line
ranges, anchors and sizes, link counts and citations. `DOC#section`, as a
`[[DOC#section]]` link writes it, adds that section's text with its
subsections; `--section HEADING` does the same by heading, anchor, or the
heading's first words. `--rendered` adds the page as rendered for reading.
`--from DOC` resolves the name as a link written in DOC would. Several
DOCs print as `{total, documents}`; names that do not resolve are listed
under `errors`, and nothing resolving exits 2.

With `--text`, a record is headed by every field, one line each: a list's
items joined after its count, a value past 100 characters cut. A field
its type's schema marks `"x-sage-show": false` is named instead, for bulk
a reader does not need (a wiki's validity keys always show); the JSON
output keeps every value. `--rendered --text` prints the same head, then
the page instead of its frontmatter. `--on DATE` says on each record's
title line (in JSON, `in_force`) whether it is in force on that date by
the wiki's `validity` keys, and if not, which bound rules it out.

### `links DOC`

The links written in DOC with their resolved paths; `--in` the links that
resolve to DOC, `--both` both; `--depth N` the documents within N hops;
`--related` related documents with the reasons.

### `query NAME`

Runs a named query from `.sage/queries/`: its rows as the presentation
lays them out, each with the record's path. `--where` narrows the rows,
`--on DATE` evaluates on that date instead of today. A `kind: board`
query prints its rows here too; its `![[query/NAME]]` embed renders the
board.

### `check [PATHS]`

The wiki gate: one sorted list of findings, each with the line the index
located it on. PATHS keep only findings in those files or folders,
`--rule a,b` only those rules. Exits 1 on an error, and with `--strict` on
a warning too.

| Rule | What it finds |
|---|---|
| `definition` | a `.sage/` file that does not read, a schema that does not compile, an expression that does not translate |
| `skipped` | a definition the engine does not evaluate, with the reason |
| `schema` | frontmatter failing the type's JSON Schema |
| `ref-dangling` | a `recordRef` field naming no record, or one of another type |
| `catalog` | a `type` the wiki does not declare |
| `id-mismatch` | an id without the type's prefix |
| `filename-mismatch` | a file not named by the type's filename pattern |
| `placement` | a record outside the folder its fields place it in |
| `embed-dangling`, `embed-cycle`, `embed-invalid` | query embeds naming no query, records embedding each other, embeds too deep or not compiling |
| `broken-link`, `broken-anchor`, `duplicate-id`, `orphan`, `outside-index` | the link graph's own findings |
| a rule's id | each declared rule, on every record it fires on |
| `logic:NAME`, `logic-load` | with `--logic`: each `.sage/logic` check's answers, and wiki code that did not load |

Outside a wiki only the link findings come back.

`--logic` adds the wiki's logic checks, run by `sage-reason` (see
`reason`). A logic finding also carries `sources` (the records it is
about; the first gives its path), `kind`, `counterexample` and `question`
when the check gives them.

### `new TYPE TITLE`

Writes a record from the type's template: the next free id (without an id
prefix, the title's slug or `--set id=ID`), placed by the wiki's folders
and named by the type's filename pattern. `--set KEY=VALUE` sets a field
(the value is YAML: `2`, `true`, `[a, b]`, `"2"` for a string). It prints
the id, the path, the gate's findings for the record and notes, such as
another record with this title. `--dry-run` writes nothing and prints the
file it would write.

### `render`

Writes every page, rendered for reading, to `dist/` (`--dist DIR`
elsewhere): wikilinks as relative links, embeds expanded, query embeds as
tables. The index skips `dist/`.

`--html` writes a site to browse instead:
- **Pages:** each page at its path with `.html`, its type and state under
  its title with the rest of its frontmatter folded below them, the wiki's
  folders beside it with its own opened, and its headings and the pages
  linking to it on the other side. A folder's `home.md` or `index.md` is the
  folder's page.
- **Generated pages:** a page per folder, and under `_sage/` a list of every
  page, a page per record type and per tag, and a search. `index.html` opens
  it.
- **Slides:** a page with `---` breaks has a Slides view.
- **Look:** WiseWare's Wise Paper design system, whose style sheet, fonts
  and logo the render writes under `dist/_sage/wise-paper/`, so a page
  loads nothing from elsewhere.
- **Highlights:** any page highlights the text its address names in
  `?hl=` in yellow, so a link can point a reader at a passage.
  - Matching ignores case, and a phrase's spaces match any white space.
  - `hl` may repeat, and `|` separates terms in one value.
  - The page scrolls to the first match, or with `#section` in the address,
    to the first one in that section.
  - Text fragments (`#:~:text=`) take the same yellow.

  For example: `notes/ranking.html?hl=bm25|title%20weight#decision`.

### `serve`

Writes the site of `render --html` and serves it on 127.0.0.1:8642 until
stopped. Every second it looks at the wiki: when a file or the wiki's
`.sage/` definitions change, it renders again and the open pages reload.
It prints a line per render.

| Option | Effect |
|---|---|
| `--port N` | Listen on port N; 0 picks a free one |
| `--bind HOST` | Listen on HOST instead, such as `0.0.0.0` for every interface in a container |
| `--dist DIR` | Write the pages under DIR instead of `<root>/dist` |
| `--mcp` | Also answer MCP at `/mcp`: the tools of [`mcp`](#mcp), over Streamable HTTP |
| `--watch` | With `--mcp`, keep the look every second and the page reloads |
| `--public-url URL` | The URL the pages are reached at from outside, as behind a proxy; MCP results link under it |
| `--wikis a,b` | MCP answers only for these wikis, by id; `SAGE_WIKIS` is the same |
| `--report-command CMD` | Offer agents `report_issue`, and run CMD on each report (below); `SAGE_REPORT_COMMAND` is the same |
| `--portal-identity` | Behind an AgentSpaces portal: add the signed-in user's id to reports (below) |

**With `--mcp`:**
- **Looking at the wiki.** The server looks at the wiki when a request
  comes, at most every two seconds, rather than every second, and pages do
  not reload. An idle server does no work, so a sandbox that sleeps while
  nobody asks can sleep. `--watch` keeps the every-second look for a server
  on your own computer.
- **One wiki per connection.** `/mcp/<id>+<id>` answers for those wikis
  alone, so that one connection, such as a connector in Claude, can be
  given one wiki.
- **The token.** With `SAGE_MCP_TOKEN` set, `/mcp` requires it as
  `Authorization: Bearer <token>`; the pages stay open, so put a proxy that
  authenticates in front of a server others can reach.
- **Browsers.** On 127.0.0.1, `/mcp` refuses requests from web pages other
  than local ones.

**Reports from agents.** With `--report-command` (or `SAGE_REPORT_COMMAND`),
agents get one more tool, `report_issue`, to say that a tool or a document
gave them trouble. Sage runs the command in the shell once per report, for
instance to file an issue:

```sh
sage serve --mcp --report-command 'gh issue create --repo acme/wiki --title "$SAGE_REPORT_TITLE" --body "$SAGE_REPORT_BODY"'
```

- **What it gets.** The report as JSON on stdin (`title`, `details`, `kind`,
  `tool`, `id`, `drives`, `user`, `sage`, `platform`, and `body`, all of it as Markdown), and
  `SAGE_REPORT_TITLE`, `SAGE_REPORT_BODY` and `SAGE_REPORT_KIND` in its
  environment. Quote them in the command, as above. The text is an
  agent's: treat it as untrusted. `SAGE_MCP_TOKEN` is not passed on.
- **The version.** `sage` is what `sage --version` prints (version, commit
  and date of the build, `+` when it had uncommitted changes), also in
  `SAGE_REPORT_VERSION`; `platform` is the server's, as `linux-x86_64`.
- **Who reported it.** With `--portal-identity`, a report carries the id of
  the user the AgentSpaces portal in front signed in, under `user` (`id` and
  `kind`), in `body` and as `SAGE_REPORT_USER`; a request without an identity
  is reported without one. The id is the portal's: no name or email address.
  Sage believes the `x-agentspaces-identity` header, so use this only where
  the portal is the one way to reach Sage. It names the reporter; it does not
  decide who may report.
- **What the agent gets.** What the command prints, such as the issue's URL,
  at most 2,000 bytes. When the command fails or takes more than 30 seconds,
  the agent hears only that; its errors go to Sage's stderr.
- **Where it is set.** Only there: a wiki's own files cannot name a command.
- **Who can report.** Anyone who can reach `/mcp`, as often as they like: set
  `SAGE_MCP_TOKEN` on a server others reach.

### `mcp`

Serves MCP over stdio, one JSON-RPC message per line, for a client that
starts the server itself, such as the Claude plugin. It answers for the
wiki, or for every wiki of the workspace the root is in or holds; `--wikis
a,b` (or `SAGE_WIKIS`) keeps only those. The indexes open, and refresh, at
the first call, so a server started in every session costs nothing until
one uses it.

The tools, the same over `serve --mcp`:

| Tool | What it returns |
|---|---|
| `drives` | Each wiki's id, name, summary, keywords, record types, documents in all and of each type (`by_type`), its named queries and about how many tokens, to choose which to search |
| `search` | Sections ranked by BM25, as `find`: `query`, optionally `drives`, `type`, `path`, `tag`, `where`, `on`, `fields` and `limit` (10, at most 50); `where` takes what `find --where` takes, the shorthand or CEL with `now` the date `on` gives (today), and `on` keeps the records in force that day |
| `list` | Documents in path order by `type`, `path`, `glob` (`kosten/*.md`, `**/categorie_*`; `*` within a folder name, `**` across folders), `tag`, `where` and `on` as `search` takes them, or `query`, a named query, with the columns it shows; optionally `fields`, `sort`, `desc` and `limit` (50, at most 500); with `depth`, a folder as `ls` shows it: the documents at most that many folders below `path` and each deeper folder with its count under `folders`, written as ids are (`notes:cases/`, which `path` takes back); over several wikis the top level is the wikis (`notes:`); the columns a named query adds come under `columns`; with `count_by`, how many have each value of a key |
| `types` | Each record type (or `type`) with its document count and fields: what the schema declares (JSON type, required, allowed values, `ref`, `format`) and what the documents use (how many have each, its values with counts when it takes at most 12 short ones, else how many distinct) |
| `fetch` | A document, or one section when the id ends in `#anchor`, as Markdown with its frontmatter and tags; a document longer than about 24,000 characters comes cut, with its outline |
| `related` | With `direction: in`, the documents that link to it; with `out`, those it links to and dangling links as written; without, every related document ranked, with the reasons |
| `report_issue` | Only with `--report-command`: passes on an issue, with `title`, `details`, and optionally `kind` (`bug`, `content` or `feedback`), `tool` and `id`; returns what the command printed under `answer` |

**A result:**
- `id` says where it is (`notes/N-4-search-ranking#decision`, with the
  wiki's id in front when there are several); pass it to `fetch` and
  `related`.
- A record's own `id` (`N-4`) is its `record_id`, beside its `type`, and
  its `status` and `summary` when it has them; `fields` asks for more
  frontmatter keys, returned under `fields`.
- Under `serve --mcp`, a result's `url` opens its page. A search result's
  `url` highlights the words that matched, and `fetch` takes `highlight` to
  light up a passage.
- On connecting, a client gets each wiki's summary and keywords and the
  wiki's `guide.md` as the server's instructions.

### `sql SELECT`

One read-only statement over the index tables; an error lists the tables
and their columns. `--limit N` (200) or `--all`.

### `reason GOAL | NAME [ARGS]`

Prolog over the wiki, answered by `sage-reason`, the reasoning command line
beside `sage`. The index becomes facts, with no second knowledge base:

| Fact | What it holds |
|---|---|
| `record(Id, Type)` | every document: its frontmatter `id`, else its file name; `Type` is `''` without one |
| `field(Id, Key, Value)` | each other frontmatter key: strings as atoms, lists as lists, maps as `Key-Value` lists |
| `link(From, To)` | a link written in `From` that resolves to `To` |
| `located(Id, Path)` | the record's file |
| `record_clause(Id, Line, Clause)` | each clause of the record's ```` ```prolog ```` blocks, as data |

The wiki's logic is `.sage/logic/*.md`: the Prolog in their
```` ```prolog ```` blocks, loaded with the facts. `consult_records(Ids)`
makes the clauses of those records run, so the logic decides which records
belong together (a spec version, say). A logic file whose frontmatter has a
`goal` is an operation named after the file; with `check:` it is also a
check of `check --logic`. `sage wiki` lists the operations.

- `sage reason 'record(Id, requirement), field(Id, status, draft)'` answers
  a goal: each answer binds its variables, with the constraints left on
  them (`X in 4..8`).
- `sage reason NAME ARGS` runs an operation, its ARGS bound to its `params`
  in order. An ARG is the Prolog term it reads as when ground
  (`'[category-meals, amount-55]'`), else an atom (`CR-7`).
- `--limit N` (50) or `--all`; `--fuel N` inferences (2e9) before a query is
  stopped, `--timeout SECONDS` (120) of wall clock before the engine is
  killed, `--stack-limit SIZE` (2g) of memory.

Wiki code is read one clause at a time: a clause that does not parse, or
calls what the prelude refuses (files, processes, the OS, the loader,
flags, module-qualified calls), is an error at its line and the rest still
loads. That refusal is a guard against mistakes, not a boundary: Prolog can
build any call at run time. The boundary is the sandbox: with
[nono](https://nono.sh) installed, the engine runs under it with no network
and nothing of the user's within reach but its own scratch folder; nono's
own profile still lets it read the system's temporary folder.
`SAGE_LOGIC_SANDBOX=off` runs it without, and the answer says `sandboxed`.

`sage-reason` runs the Prolog engine that ships beside it, in the same
archive. `SAGE_REASON` names the `sage-reason` binary.

### `facts`

What `reason` sees: each predicate with its count, the operations and the
wiki code that did not load. `--record ID` prints that record's facts and
clauses as Prolog; `--program` the whole program the engine loads.

## Naming documents

A DOC is a path (absolute, relative to the current folder or to the root)
or any name a `[[wikilink]]` accepts: the file stem, the frontmatter `id`,
an alias or the title. A name resolves within the current wiki first.
In `show`, `ID:DOC` names DOC in another wiki of the workspace
(`beta:notes/coast`), by the id `wiki` and `wikis` list for it.

## Selecting records

`--where` takes CEL over the record `r`, compiled to SQL the way rules
and queries are:

```sh
sage find --where 'r.status == "open" && r.priority > 2'
sage find --where 'has(r.plan)' --where '"ux" in r.labels'
```

`now` (today) and `constants` (from `wiki.yaml`) are in scope. Field
reads, comparisons, `&&` `||` `!`, arithmetic, `in`, `has()`, `size()`,
`exists()` and `all()` over a list field, the string functions
`startsWith`, `endsWith`, `contains`, `lowerAscii`, `upperAscii`, `trim`,
and `date()`, `timestamp()`, `duration()` translate. `matches()`, `map()`,
`filter()` and timestamp accessors do not, and are an error, never a
fallback. A missing field matches no comparison. Dates are `YYYY-MM-DD`
text.

The shorthand `key=value`, `key!=value`, `key` (present) and `!key`
(absent) matches values the way links resolve: any case, a `[[link]]`
reduced to its name.

`--on DATE` keeps the records in force on DATE, the date of the case, by
the `validity` keys `wiki.yaml` names, both bounds inclusive and a
missing one open. Without `--on`, every version comes back; in a wiki
that names no validity keys, `--on` filters nothing and says so on
stderr. `--now DATE` is the older name of the same flag.

## Output and errors

- A list carries `total` (how many there are) and `truncated` (true when
  it stops short; raise `--limit` or pass `--all`). With `--text`, a short
  list says so on stderr.
- `check`, `render` and `show --rendered` report findings as
  `{severity: error|warn|info, rule, path, line, message}`.
- A type, field, tag, query, rule or document the index does not know is
  an error naming the closest known ones, never an empty answer.
- Exit 0 when done, 1 when `check` found what fails it, 2 on a usage or
  input error, with `{"error": message}` on stderr.
- Commands that were merged into others (`index`, `db-path`, `queries`,
  `tags`, `docs`, `search`, `doc`, `resolve`, `backlinks`, `reach`,
  `related`, `graph`, `lint`) exit 2 naming their replacement.
