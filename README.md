# fmw

fmw is a small command-line issue tracker for people and coding agents who want to keep a
project's tasks in a plain file and ask which ones can be started now.

Each project has one JSONL file, `<project>/.work/issues.jsonl`. There is no daemon and no
server. The tool is a single Python script that uses only the standard library. It tracks two
relationships: `parent` (epics) and `blocked_by` (ordering). It was written as a smaller
alternative to [beads](https://github.com/gastownhall/beads), and includes a converter from it.

## Example

Run in a directory called `demo`. IDs end in three random characters, so yours will differ.

```console
$ fmw create "Design the export format" -p 1
demo-0ao
$ fmw create "Build the exporter" -p 1 --blocked-by demo-0ao
demo-via
$ fmw ready
demo-0ao       [p1 task open] Design the export format
$ fmw blocked
demo-via       [p1 task open] Build the exporter  (blocked-by:demo-0ao)
$ fmw close demo-0ao
closed demo-0ao
$ fmw ready
demo-via       [p1 task open] Build the exporter
```

## Install

Requires Python 3.8 or later on macOS or Linux.

```sh
git clone https://github.com/evangstav/fmw.git
cd fmw
mkdir -p ~/.local/bin
ln -s "$PWD/fmw" ~/.local/bin/fmw    # or run ./fmw directly
```

`~/.local/bin` must be on your `PATH`.

## Commands

```text
fmw create "<title>" [--type T] [-p N] [--parent ID] [--blocked-by ID] [--repo R]
                     [--assignee A] [--label L] [--body TEXT]
fmw ready   [--assignee A] [--repo R]    open issues with no open blocker
fmw blocked                              unfinished issues that have an open blocker
fmw list    [--status S] [--parent ID] [--label L] [--assignee A]
fmw show    <id>                         an issue and its children
fmw epic    <id>                         an epic and its children, with a done/total count
fmw board                                the whole project as Markdown
fmw update  <id> [--status S] [-p N] [--title T] [--assignee A] [--parent ID] [--repo R]
                 [--external URL] [--add-block ID] [--rm-block ID]
                 [--add-label L] [--rm-label L]
fmw link    <id> [--blocked-by ID] [--parent ID]
fmw close   <id> [--reason TEXT]
```

`create`, `ready`, `blocked`, `list`, `show` and `epic` print JSON when given `--json`.

### Which file is used

Every command picks its store in this order. Flags go after the subcommand.

1. `--store <path>`
2. `$FMW_STORE`
3. `--project <slug>`, meaning `<root>/<slug>/.work/issues.jsonl`. The root is `--root`, then
   `$FMW_ROOT`, then `~/workspace`.
4. The nearest existing `.work/issues.jsonl`, searching up from the current directory
5. `.work/issues.jsonl` in the current directory, which `create` will make

## How it works

Each line of the file is one issue:

```jsonc
{
  "id": "demo-via",           // <project>-<three base-36 characters>
  "project": "demo",
  "title": "Build the exporter",
  "status": "open",           // open | in_progress | blocked | done | deferred
  "type": "task",             // task | bug | feature | epic | chore
  "priority": 1,              // lower numbers sort first; default 2
  "parent": null,             // id of the epic it belongs to
  "blocked_by": ["demo-0ao"], // ids that must be done first
  "repo": null,               // free text, for filtering
  "assignee": null,
  "labels": [],
  "body": "",
  "created_at": "2026-01-15T09:00:00Z",
  "updated_at": "2026-01-15T09:00:00Z",
  "closed_at": null,
  "close_reason": null,
  "external": null            // URL or id of the same item in another tracker
}
```

An issue is ready when its status is `open` and every id in `blocked_by` is `done`. An id that
is not in the file counts as done, so a blocker in another project does not hold up this one.

Writes go to a temporary file that then replaces the store.

## Converting from beads

```sh
python3 migrate_beads.py path/to/project
```

This reads `.beads/issues.jsonl` in the project and writes `.work/issues.jsonl` beside it. The
beads file is not changed, but an existing `.work/issues.jsonl` is overwritten. Use `--src` to
read another export and `--out` to write to another project directory. `--people <file.yaml>`
maps owners to assignee ids and needs PyYAML.

## Limitations

- There is no file locking. If two commands write at the same time, one change can be lost.
- Every command reads the whole file, and every write rewrites it.
- `blocked_by` and `parent` ids are not checked. A mistyped blocker counts as done, and a cycle
  leaves its issues blocked.
- There is no delete command. Edit the file to remove an issue.
- The converter has no automated tests.

## Tests

```sh
./test.sh
```

This is a smoke test of the main commands. It needs Bash and `python3`.

## Licence

No licence has been chosen yet.
