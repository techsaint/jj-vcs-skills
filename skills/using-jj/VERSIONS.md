# Version notes (jj CLI)

This pack is written for **jj 0.47.1**. Official docs:
https://www.jj-vcs.dev/v0.47.1/

Check `jj --version`. On **0.47.1**, follow the guides plus **Current line**
below. On an **older** CLI, use the matching section (or install tag
`using-jj/jj-<that-version>` for a snapshot that does not mention later lines).

Older official manuals: https://www.jj-vcs.dev/v0.47.0/ ·
https://www.jj-vcs.dev/v0.46.0/ ·
https://www.jj-vcs.dev/v0.45.1/ ·
https://www.jj-vcs.dev/v0.45.0/ ·
https://www.jj-vcs.dev/v0.44.0/ ·
https://www.jj-vcs.dev/v0.43.0/ · https://www.jj-vcs.dev/v0.42.0/ ·
https://www.jj-vcs.dev/v0.41.0/ · https://www.jj-vcs.dev/v0.40.0/

---

## Current line — 0.47.1

**Patch on 0.47.0.** 0.47.1 fixes a dependency error that broke the official
**Linux** 0.47.0 builds (the 0.47.0 Linux binary fails revsets with
`revset-aliases… stack limit reached` — use 0.47.1 on Linux). It also
deprecates the `git.sign-on-push` boolean in favor of
`revsets.git-sign-on-push` (default `none()`; `true` migrates to
`~signed() & mine()`).

What the 0.47 line adds or changes vs **0.46**:

### `jj file search` binary handling

Binary files (a null byte in the first 8000 bytes) now print
`Binary file matches: <path>` instead of raw bytes. Flags:

```bash
jj file search --binary-as-text <pattern>   # treat binary files as text
jj file search --skip-binary <pattern>      # skip binary files
```

On **0.46 and older**, these flags do not exist (raw bytes could be printed).

### `jj resolve --tool :editor`

Built-in `:editor` merge tool opens the conflicted file with conflict markers
in `ui.editor` (`$EDITOR`). Unlike other merge tools it supports conflicts
with **more than two sides**; conflict markers left in the file stay as a
partially resolved conflict. On **0.46 and older**, no `:editor` tool.

### Non-colocated Git refs: `jj git fetch` / `push`

In **non-colocated** workspaces, `jj git fetch` and `jj git push` no longer
update remote-tracking Git refs. Run `jj git export` to export remote
bookmarks to Git. Also `jj git import; jj undo; jj git import` no longer
re-imports external changes (use `jj git export`); `jj git fetch; jj undo;
jj git fetch` still works. On **0.46 and older**, fetch/push updated Git
refs.

### Colocated staging area

In colocated workspaces, `jj describe -r@`, `jj restore --into=@`, etc. no
longer reset the Git staging area (matching snapshotting). `jj new @-` still
resets it.

### Workspace and config changes

- `jj workspace add` operations are attributed to the workspace the command
  ran in, so `jj undo` there undoes them instead of refusing (0.47+).
- `jj workspace add -r` with an invalid revision no longer leaves a
  half-created workspace; `jj workspace remove` can remove stale workspaces.
- `jj config gc` also cleans workspace configs whose paths no longer exist.

### Prompt / sign-on-push notes

- `jj next`, `jj prev`, and `jj converge` accept a change-ID prefix when
  prompting; the special `q` choice is removed (EOF cancels; `converge` EOF
  exits with error).
- `jj git push` with sign-on-push signs commits in a separate operation
  before pushing. 0.47.1 config key: `revsets.git-sign-on-push`.
- `jj file search` no longer prints the "early version / not concurrent"
  warning.

### Other 0.47 notes

- Templates: top-level `revset(revset) -> List<Commit>`;
  `Commit.contained_in(Stringify)`; `TreeEntry.removed_values()` /
  `.added_values()`; `TreeValue.object_id()` / `.file_type()` /
  `.executable()`; `WorkspaceRef.current_workspace()`.
- `Timestamp.format()` now uses jiff strftime syntax (most directives
  unchanged; `%v`/`%+` removed; `%c`/`%x`/`%r`/`%f`/`%Z` changed;
  `json(timestamp)` UTC offset is `+00:00`, not `Z`).
- Bookmark/tag lists include absent targets for conflicted entries;
  `.removed_targets()` / `.added_targets()` return `List<Option<Commit>>`.
- Diff hunk headers include symbol context; deep revset/template nesting is
  rejected instead of crashing.

Still true on 0.47 (from earlier lines): `jj file edit` / `jj file delete`;
`jj workspace add --[no-]colocate` / `workspace remove`; `jj undo`/`jj redo`
cross-workspace guard (`--allow-cross-workspace`); repeatable
`jj git push --remote` + `revsets.git-push`; `jj bisect run
--trust-endpoints`; `jj run --sparse-patterns`; `jj util diff`; `jj converge`;
config `--file` / first `--user` file; `jj run` stops on a failed child unless
`--ignore-errors`; tracked tags; clone `--tag` (not `--fetch-tags`);
file-search line output; `jj run` oldest-first plus `--passthrough` /
`--ignore-changes`; `merge_point(x)`; real `jj run` (0.43+); do not use
removed git-head / git-refs revsets or `refs/heads/…` symbols.

---

## If you are on 0.47.0

Same CLI as 0.47.1 except: `git.sign-on-push` is still a boolean (0.47.1
deprecates it for `revsets.git-sign-on-push`), and **the official Linux 0.47.0
binary is broken** (dependency error; revset aliases fail with `stack limit
reached`) — prefer 0.47.1 on Linux. Apply the 0.47 notes above.

---

## If you are on 0.46.0

What 0.46 adds or hardens vs **0.45**:

### `jj file edit` / `jj file delete`

Edit or delete a file in **any revision** without changing the working
copy. The revision is rewritten and descendants rebase on top.

```bash
jj file edit -r <revset> path/to/file   # opens $EDITOR on that revision’s file
jj file delete -r <revset> path/to/file # removes from that revision
```

`-r` defaults to `@`. Existing files are opened from the revision’s
contents; a new file is created if absent. Conflicted files are
materialized with conflict markers (editing them resolves). On **0.45 and
older**, these subcommands do not exist.

### `jj workspace add --[no-]colocate` and `jj workspace remove`

- `jj workspace add --colocate` / `--no-colocate` controls whether a Git
  worktree is created alongside the workspace. Default colocation follows
  the `git.colocate` config when the current workspace is colocated.
- `jj workspace remove <WORKSPACES>...` removes the workspace **and its
  directory** from disk (working-copy state is snapshotted first; the main
  workspace cannot be removed). `jj workspace forget` stays metadata-only.
- `jj git colocation status|enable|disable` now work on child workspaces.
- `jj workspace list` / `root` no longer omit unreachable paths.

On **0.45 and older**, `workspace remove` and `--colocate` do not exist.

### `jj undo` / `jj redo` cross-workspace guard

By default, `jj undo` and `jj redo` **refuse** to undo/redo an operation
performed in another workspace. Pass `--allow-cross-workspace` to do it
anyway, or use `jj op revert` for a specific operation. On **0.45 and
older**, there is no guard and no such flag.

### `jj git push --remote` (repeatable) and `revsets.git-push`

`--remote` can be repeated and takes string patterns (e.g. `--remote '*'`),
pushing to multiple remotes at once; `git.push` config accepts a pattern or
array. The default push target is configurable via `revsets.git-push`.
On **0.45 and older**, `--remote` takes a single remote name.

### `jj bisect run` endpoint checks

Before bisecting, `jj bisect run` verifies `COMMAND` succeeds for every
revision assumed good and fails for every revision assumed bad (reversed
with `--find-good`). Pass `--trust-endpoints` to skip the checks. On
**0.45 and older**, there are no endpoint checks and no such flag.

### `jj run --sparse-patterns`

`copy` (default), `full`, or `empty` — controls sparse patterns in the
isolated working copies `jj run` creates. On **0.45 and older**, absent.

### Other 0.46 notes

- `jj split` now opens a **single editor session** for the split commits’
  descriptions (no per-commit prompts).
- `jj util diff <path1> <path2>` compares files on disk (also `--git`,
  `--color-words`, `--tool`, `-w`).
- `aliases.<name>.enabled = false` disables an alias; `ui.editor` accepts
  `$path` / `$line`; template `List.get()` / `.first()` / `.last()` return
  `Option<T>` (no out-of-bounds error); `fill` gains `break_words`;
  `json({...})` map literals; `TreeEntry.normal_value()` / `TreeValue`.
- `fix.tools.<name>.line-range-args` replaces `line-range-arg`.
- Minimum `git` is now **2.42.0** (`jj workspace add` uses `git worktree add
  --orphan`); MSRV 1.97.1.

Still true on 0.46 (from earlier lines): `jj converge`; config `--file` /
first `--user` file; `jj run` stops on a failed child unless
`--ignore-errors`; tracked tags; clone `--tag` (not `--fetch-tags`);
file-search line output; `jj run` oldest-first plus `--passthrough` /
`--ignore-changes`; `merge_point(x)`; real `jj run` (0.43+); do not use
removed git-head / git-refs revsets or `refs/heads/…` symbols.

---

## If you are on 0.45.1

Same CLI as 0.45.0 (0.45.1 is a patch: crate-publish / `cargo install` and
SHA-256 Git signature storage). Apply the 0.45 notes below.

**No** `jj file edit` / `delete`, `workspace remove` / `--colocate`,
`--allow-cross-workspace`, `--trust-endpoints`, `run --sparse-patterns`,
or repeatable `git push --remote` (all 0.46+).

---

## If you are on 0.45.0

What 0.45 adds or hardens vs **0.44**:

### `jj converge`

Resolves **divergent changes** (same change ID, more than one visible
revision). Groups the search revset by change ID, tries heuristics, and
replaces the divergent revisions with one solution. Descendants rebase;
local bookmarks move to the solution. Review with `jj op show -p` /
`jj evolog`; `jj undo` if the result is wrong.

```bash
jj converge --no-interactive
jj converge -r 'visible_heads()' --no-interactive
```

`--no-interactive` prints a warning and exits without changing the repo
if prompting would be required (prefer this in agents). Default search
is `revsets.converge` if you omit `-r`.

On **0.44 and older**, `jj converge` does not exist.

### Config `--user` / `--file`

`jj config edit|set|unset --user` writes the **first loaded** user
config file (`~/.config/jj/config.toml` or the first `conf.d/` file),
not an interactive picker. Use `--file PATH` to target a specific file.

### `jj run` stops on failure

Default: if a child exits nonzero, remaining revisions are **not** run.
`--ignore-errors` still continues (same flag as 0.44).

### Other 0.45 notes

- Default `immutable_heads()` includes `untracked_remote_tags()`.
- Non-colocated `jj git import` no longer imports a detached Git HEAD.

Still true on 0.45 (from earlier lines): tracked tags; clone `--tag`
(not `--fetch-tags`); file-search line output; `jj run` oldest-first
plus `--passthrough` / `--ignore-changes`; `merge_point(x)`; real
`jj run` (0.43+); do not use removed git-head / git-refs revsets or
`refs/heads/…` symbols.

---

## If you are on 0.44.0

Apply the 0.43 notes below, plus:

- Tracked tags: `jj tag track`/`untrack`; `jj git push --all` includes
  tags; `--allow-conflicts`. Clone: `--tag=PATTERN`, not `--fetch-tags`.
- File search prints matching lines (`--name-only` for paths only).
- `jj run` oldest-first; `--passthrough` / `--ignore-changes` /
  `--ignore-errors`.
- `merge_point(x)`; `builtin_log()`.
- **No** `jj converge`. Config `--user` may still prompt when multiple
  user files exist. `jj run` without `--ignore-errors` may have kept
  going after a failed child (0.45 stops).

---

## If you are on 0.43.0

Apply the 0.42 notes below, plus:

- **`jj run` is real** (isolated WC per revision, amend, descendant rebase).
  No `--passthrough` / `--ignore-changes` / `--ignore-errors`.
- `jj show --reversed`; `forks()` revset.
- `git_head()` / `git_refs()` **removed**; `refs/heads/…` symbols do not
  resolve; `jj bookmark track`/`untrack` take `<bookmark>@<remote>` only.
- Fetch rebases descendants of change-ID-rewritten revisions more completely
  than 0.42.
- **No** `jj tag track`/`untrack`. Clone still has `--fetch-tags=…` (removed
  on 0.44). File search prints **paths**, not every matching line.
- `jj git push --all` is bookmarks only (0.44 also pushes tags).

---

## If you are on 0.42.0

Apply the 0.41 notes below, plus:

- `jj show` takes `[REVSETS]...` (multi-rev).
- `jj util backend name` prints the commit backend (usually `git`).
- Fetch may generate evolution from change IDs and rebase descendants.
- Removed (hard-fail): `jj git push --allow-new`; `jj describe`/`commit`
  `--author` / `--reset-author` / `--no-edit` / `--edit`; `jj metaedit
  --update-committer-timestamp`; config `git.auto-local-bookmark` /
  `git.push-new-bookmarks`.
- `jj describe --editor` and `jj new --no-edit` still exist (different commands).
- **`jj run` is still a stub** — not a working workflow.

---

## If you are on 0.41.0

- `--no-integrate-operation` exists (absent on 0.40).
- `jj file search --pattern` omitted kind defaults to **regex:**, not glob.
  Use `regex:…` or `glob:…` explicitly.
- `jj git push --all` / `--tracked` / `-r` may **skip** private/conflict
  bookmarks (exit 0 is not proof everything pushed).
- Clone bookmark/tag patterns live in **jj repo settings**, not only
  `.git/config`.
- Prefer `Operation.attributes()` over deprecated `Operation.tags()`.
- No multi-rev `jj show`, no real `jj run`, no `jj util backend name`.

---

## If you are on 0.40.0

Guides use modern surfaces (`jj git init`, `jj bookmark`, `jj squash
--from/--into`, `jj undo`, `bookmarks()`). Do **not** use 0.41+ flags
(`--no-integrate-operation`) or 0.43+ `jj run`. File-search pattern default
may not be regex. Bulk push may still hard-fail instead of skipping.
