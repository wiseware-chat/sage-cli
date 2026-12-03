# sage

`sage` answers questions about a folder of Markdown: notes, an Obsidian vault
or a Sage wiki. It keeps an index of every file in the folder and answers
from it: ranked full-text search over heading sections, the `[[wikilink]]`
graph both ways, frontmatter as rows you can filter and sort, and in a wiki
the record types, rules and named queries its `.sage/` folder declares. It
writes nothing to your folder except the records you ask it to create.

It is made for AI agents, which is why every answer is one JSON object, but
`--text` prints the same answer for people. The [Claude plugin](../README.md#install)
runs it for your agent; this page is for running it yourself.

- [The full command reference](cli-reference.md): every command, option,
  finding and expression.
- [sage-reason](sage-reason.md): `sage reason` and `sage check --logic`,
  Prolog over a wiki.
- [sage-eval](sage-eval.md): measure how well agents work with `sage`.

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/wiseware-chat/sage-cli/main/install.sh | sh
```

This puts `sage` in `~/.local/bin` (`SAGE_INSTALL_DIR` chooses another
folder) with `sage-reason` beside it, and adds the Claude plugin when Claude
Code is on your `PATH` (`SAGE_NO_PLUGIN=1` skips it). Run it again to update.
Builds exist for macOS on Apple silicon and Linux on x86_64 and arm64.

```sh
sage --version
```

## First steps

In any folder of Markdown:

```sh
sage find 'coastal survey' --text          # ranked sections: heading, line, snippet
sage show notes/coast --text               # frontmatter, outline with line ranges, links
sage show 'notes/coast#cliffs' --text      # one section's text
sage links notes/coast --in --text         # what links to it
sage check --text                          # broken links and anchors, duplicate ids
```

Read the sections `find` and `show` point at rather than whole files: each
section comes with its heading, anchor, lines and size.

`sage` works out the folder on its own: the nearest folder up from where you
are that has `.sage/`, `.obsidian/` or `.wisedrive/`, else the current
folder. `--wiki DIR` names another folder, and in a folder of several wikis
`--wiki ID` names one by its id.

## Notes as data

Frontmatter is queryable. A record's `type` is the kind of note it is:

```sh
sage find --type ticket --where 'r.status == "open" && r.priority > 2' --text
sage find --type ticket --count-by status --text
sage sql 'SELECT path, title FROM documents ORDER BY path LIMIT 5'
```

`--where` takes [CEL](cli-reference.md#selecting-records) over the record `r`;
`sage sql` runs one read-only statement over the index.

## Wikis

A wiki is a folder with `.sage/wiki.yaml`. Its `.sage/` folder gives the
notes a structure that `sage` holds them to, each declaration a small
Markdown file:

| In `.sage/` | What it declares |
|---|---|
| `wiki.yaml`, `wiki.md` | the wiki's id and what it is for |
| `types/<type>/` | a kind of record: its JSON Schema, template and id scheme |
| `folders/` | where each kind of record is filed |
| `rules/` | what a correct record satisfies, in CEL |
| `queries/` | lists you pull often, as tables |
| `logic/` | Prolog over the records, for [sage-reason](sage-reason.md) |

A `guide.md` at the wiki's root says how the wiki is meant to be worked.
Start every session in a wiki with:

```sh
sage wiki --text            # the types and their required fields, queries, rules, the guide
sage wikis --text           # in a folder of wikis: each wiki with its id and summary
```

Then:

```sh
sage new ticket "Login fails" --set priority=3   # a record from the template, numbered and filed
sage query open --text                            # a named query
sage check --text                                 # the gate: schemas, references, filing, rules
sage render --html                                # the wiki as a site of HTML pages in dist/
sage serve                                        # that site on 127.0.0.1, rebuilt on every edit
sage serve --mcp                                  # and MCP at /mcp: search, list, types, fetch, related
```

`sage check` is the gate after editing: it exits 1 on an error, and with
`--strict` on a warning too.

## The site and the MCP server

**The site.** `sage render --html` turns a wiki into pages to read in a
browser: each note with its properties, its folder, its headings and what
links to it, with a search and a page per type and per tag. `sage serve`
serves them on your computer and renders again on every edit. Add `?hl=`
and a word or phrase to a page's address to highlight it in yellow, as in
`…/ranking.html?hl=title%20weight`.

**The MCP server.** An agent can search a wiki through MCP instead of the
command line:
- `sage mcp` serves it over stdio. The plugin starts it for you.
- `sage serve --mcp` serves it at `/mcp` beside the site.

The tools:
- `drives` lists the wikis;
- `search` finds sections;
- `fetch` reads a document or a section, with its embeds and query tables
  filled in (`source: true` gives the Markdown as written);
- `related` follows links in or out;
- `report_issue`, when the server has a report command, tells its maintainers
  about a problem.

Each result links to its page, with the words that matched highlighted.

**Scoping and remote use.**
- `--wikis a,b` or `SAGE_WIKIS` limits a server to those wikis, and
  `/mcp/<id>` limits one connection to one wiki.
- For a server others reach, such as in a container, see `serve` in
  [the command reference](cli-reference.md#serve):
  - `--bind 0.0.0.0` and `--public-url` serve it from a container.
  - `SAGE_MCP_TOKEN` guards `/mcp`; the pages stay open, so put a proxy
    that authenticates in front.
  - `--report-command` sets what runs when an agent reports an issue.

## Output

- One JSON object on stdout; `--text` for people.
- Lists carry `total` and `truncated`; `--limit N` or `--all` for more.
- A `notes` list says what a command could not do or what is left, such as
  the fields a new record still needs.
- A name `sage` does not know (a type, a field, a document) is an error that
  names the closest known ones, never an empty answer.
- Exit 0 is done, 1 is a failing check, 2 is a usage or input error with
  `{"error": ...}` on stderr.

## Where things live

- The index: one SQLite database per wiki in your cache folder
  (`~/Library/Caches/sage-index` on macOS, `~/.cache/sage-index` on Linux).
  `SAGE_INDEX_CACHE` moves it and `--db FILE` names the file. It is rebuilt
  from your files, so deleting it loses nothing; every command brings it up
  to date first, rereading only what changed.
- Hidden folders, `node_modules`, `target`, `vendor` and a wiki's `dist/` are
  not indexed.

`sage --help` lists every command and option.
