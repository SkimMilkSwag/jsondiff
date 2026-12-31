# jsondiff

A small CLI tool that diffs two JSON values (files or literals) and prints a
human-readable summary of exactly what changed — added keys, removed keys,
type changes, and value changes, with full path traces.

## Install

```bash
pip install -e .
```

## Usage

```bash
# Two files
jsondiff old.json new.json

# Literal JSON strings
jsondiff '{"a":1,"b":2}' '{"a":1,"c":3}'

# Exit code 1 when differences exist (useful in CI)
jsondiff -q before.json after.json && echo "identical" || echo "changed"

# Self-documenting alias for the CI exit-code flag
jsondiff --fail-on-change old.json new.json

# Machine-parseable output: JSON list of change records
jsondiff --compact old.json new.json

# Change-count summary by kind (added/removed/changed/type + total)
jsondiff --stats old.json new.json

# Diff arrays of objects by a key field instead of position
jsondiff --key id old.json new.json

# Restrict the diff to specific keys (inverse of --ignore); a bare name
# matches at every level, a full path like '$.a.b' targets one location
jsondiff --include name,version old.json new.json

# Strict comparison: dict key order and int/float form (1 vs 1.0) are diffs
jsondiff --no-normalize old.json new.json

# Order change records by JSON path instead of diff order (stable output)
jsondiff --sort old.json new.json

# Report only changes at or above nesting depth N (root document is depth 0)
jsondiff --depth 2 old.json new.json
```

## Output

Human-readable (default):

```
3 difference(s) found:
  $.b: - 2
  $.c: + 3
  $.nested.x: True -> False
```

### Value normalization

By default jsondiff compares values *semantically*: dict key order is ignored
and `1` equals `1.0` (they are the same JSON number), so a re-serialized or
reordered document that changed nothing produces no diff — which is what you
want when gate-checking rendered artifacts against committed copies. Pass
`--no-normalize` to compare the written form instead, where key reordering and
`1` vs `1.0` are reported as changes:

```bash
jsondiff '{"x": 1, "y": 2}' '{"y": 2, "x": 1}'          # clean (normalized)
jsondiff --no-normalize '{"x": 1, "y": 2}' '{"y": 2, "x": 1}'  # 1 difference
```

`--no-normalize` works with every other flag (`--compact`, `--stats`, `-q`).

`--compact` prints a JSON array instead, for scripting or piping into other
tools. Each record carries the path, change kind, and old/new values (type
changes also include the old/new type names):

```json
[
  {
    "path": "$.c",
    "kind": "added",
    "new": 3
  },
  {
    "path": "$.nested.x",
    "kind": "changed",
    "old": true,
    "new": false
  }
]
```

An identical pair serializes to `[]`.

### Change-count summary (`--stats`)

`--stats` replaces the change listing with a per-kind count, useful for
dashboards or CI gates that care about *how much* changed rather than *what*:

```
  added: 1
  removed: 1
  changed: 0
  type: 0
  total: 2
```

All four kinds are always shown (zero-filled), plus a `total`. `--stats` takes
precedence over `--compact` if both are given.

### Per-key summary (`--summary`)

For large documents, `--summary` answers *which* top-level sections changed
rather than listing every change: one row per top-level key with its
added/removed/changed/type counts and a total, plus a grand-total line:

```
key                     added  removed  changed  type   total
a                       0        0         1         0       1
gone                    0        1         0         0       1
cfg                     0        0         1         0       1
new                     1        0         0         0       1
TOTAL                   1        1         2         0       4
```

Changes are attributed to the first top-level key in their path (array
brackets roll up to the array's own name), so a deep change under `$.svc.db`
counts against `svc`. A clean diff prints `No differences.`. `--summary`
takes precedence over `--stats` and `--compact` if more than one is given.

### Keyed array diffing (`--key`)

By default arrays are compared positionally, so reordering or inserting an
element makes everything after it look changed. Pass `--key FIELD` (or
`diff(a, b, key_field="FIELD")` in the library) and any array of objects that
carries `FIELD` is matched by its value instead:

```bash
jsondiff --key id old.json new.json
```

```
3 difference(s) found:
  $.u<id>.n: 'b' -> 'c'
  $.u[1]: - {'id': 1, 'n': 'a'}
  $.u[3]: + {'id': 3, 'n': 'd'}
```

Added/removed elements are reported with their key value in the path; pure
reordering produces no differences. Arrays without the field (or non-object
arrays) still fall back to positional comparison.

`--key` combines with `--stats` and `--limit` like any other flag — the counts
cover the matched pairs' changes, capped to the first N when `--limit` is set:

```bash
jsondiff --key id --stats --limit 1 old.json new.json
#   added: 0
#   removed: 0
#   changed: 1
#   type: 0
#   total: 1
#   ... and 3 more change(s) not shown (diff capped by --limit)
```

So `--key id --stats` answers "how many members changed, were added, or were
removed" for a keyed array, and adding `--limit N` keeps the report scannable
while the note tells you the true remainder.

### Restricting the diff to specific keys (`--include`)

`--ignore` suppresses listed keys; `--include` is its inverse — a *leaf*
allowlist that reports only changes to object members whose name (or full JSON
path) is listed, skipping everything else. It's for narrowing a large document
down to one or two fields of interest:

```bash
jsondiff --include name,version old.json new.json
```

A bare name (`name`) matches that key at **every** nesting depth and also covers
a whole array element list (so `--include tags` reports every `tags[i]`
change). A full JSON path (`$.cfg.build`) targets one specific location only.
We still *descend* through non-matching containers, so a deeper listed key is
found — the allowlist gates which changes are **reported**, not which nodes we
walk. `--ignore` and `--include` combine: a member must be in the include set
**and** not ignored. In the library: `diff(a, b, include=frozenset({...}))`.

```bash
# only $.name is reported; build/other are skipped
jsondiff --include name '{"a":1,"b":2}' '{"a":9,"b":3}'   # [] (a not listed)
jsondiff --include a,b   '{"a":1,"b":2}' '{"a":9,"b":3}'  # $.a + $.b changed
```

### Wildcard patterns (`*.key` / `$.a.*`)

Both flags accept patterns whose last segment is `*`, which claims **every
member of the object at that location** (one level deep — nested children are
not reached, and a pattern whose last segment isn't `*` stays a literal path):

```bash
# every member of $.cfg is suppressed; $.build elsewhere still diffs
jsondiff --ignore '$.cfg.*' old.json new.json

# report only the members of $.server and the top-level name
jsondiff --include '$.server.*,name' old.json new.json
```

In the library the patterns arrive as the second element of the tuples
`parse_ignore()` / `parse_include()` return: `diff(a, b, ignore_wild=frozenset({"$.cfg.*"}))`.

### Capping the change count (`--limit`)

For documents with hundreds of differences, `--limit N` prints at most N
changes (in diff order) so the report stays scannable — the first N are shown,
and the human-readable output, `--stats`, and `--summary` append a tail line
saying how many more changes were not shown:

```bash
jsondiff --limit 5 old.json new.json
# 5 difference(s) found:
#   ... (first five changes)
#   ... and 137 more change(s) not shown (diff capped by --limit)
```

`--compact` stays pure JSON (just the kept records, so it still pipes into
other tools). When `--limit` caps the diff, `--compact` emits only those
kept records — the overflow count is *not* in the JSON payload, so a capped
compact output is indistinguishable from a full one unless you check the
exit code or run `--stats` alongside it. `-q` still exits 1 when *any*
difference exists — a cap limits what you see, not whether the gate fails.
`0` (or a negative value) means no limit, which is also the default without
the flag. In the library: `diff(a, b).truncate(5)` caps a `Diff` the same
way and records the overflow in its `truncated` counter.

`--limit` combines with every other output flag — the counts it produces are
the counts of the *kept* records, with the note covering the rest:

```bash
jsondiff --limit 2 --stats old.json new.json
#   added: 0
#   removed: 0
#   changed: 2
#   type: 0
#   total: 2
#   ... and 2 more change(s) not shown (diff capped by --limit)

jsondiff --limit 2 --summary old.json new.json
# key                     added  removed  changed  type   total
# a                       0        0         1         0       1
# b                       0        0         1         0       1
# TOTAL                   0        0         2         0       2
# ... and 2 more change(s) not shown (diff capped by --limit)

jsondiff --limit 2 --compact old.json new.json
# [ {"path": "$.a", ...}, {"path": "$.b", ...} ]   # just the kept records
```

So `--stats --limit N` answers "how much changed, at most N shown" — the
`total` reflects the cap, and the note tells you the true remainder.

### Stable ordering (`--sort`)

By default change records appear in *diff order* — the order the recursive
walk encounters them, which follows each document's key insertion order. That
is usually what you want (it mirrors how you read the file), but it makes
output depend on how the JSON was written: re-serializing a document with
sorted keys reshuffles the report even when nothing changed semantically.

`--sort` reorders the change records by JSON path (lexicographic) before any
output mode renders, so the listing is stable across runs and independent of
key order:

```bash
jsondiff --sort old.json new.json
#   2 difference(s) found:
#     $.a: 2 -> 8      # sorted by path, not document order
#     $.z: 1 -> 9
```

It applies to every output mode — the human-readable report, `--compact`
(records come back in path order), `--stats`, and `--summary` (row order
follows the first change's path). Sorting is stable: records sharing a path
keep their diff order. In the library: `diff(a, b).sort_by_path()` reorders a
`Diff` in place and returns it for chaining.

`--sort` combines with `--limit`: the cap keeps the first N records *in diff
order* (the walk's natural output), then those kept records are sorted — so
`--limit 2 --sort` shows the two earliest changes, path-sorted. Counts under
`--stats`/`--summary` are unaffected either way; sorting reorders what you
see, it never changes how much changed.

### Filtering by nesting level (`--depth`)

`--depth N` reports only change records at or above nesting depth N — the root
document is depth 0, so `--depth 1` keeps top-level member changes and drops
everything nested inside them. It's for answering "did anything *deep* move"
without reading the whole report:

```bash
jsondiff --depth 2 old.json new.json   # only changes at $.a.b or deeper
```

Depth counts `.member` steps only — array brackets do not add depth, so an
element change (`$.tags[1]`) sits at its owning array's level, and a keyed-array
change (`$.u<id>.n`) counts the key's own member steps. A depth of 0 or below
keeps everything (matching `--limit`'s no-op convention), and the filter applies
to every output mode: `--stats`, `--summary`, and `--compact` all see only the
kept levels, so their counts and rows reflect what survived the filter. In the
library: `diff(a, b).keep_depth_at_least(N)` filters a `Diff` in place and
returns it for chaining; unlike `truncate()`, it leaves the `truncated` counter
alone (a depth filter answers *which levels changed*, not how many more exist).

`--depth` composes with `--include`/`--ignore`: those gate which records the
walk *produces* (by key name or path), and `--depth` then filters the produced
records by level — so `--include host --depth 2` reports only `host` changes
that sit at depth 2 or deeper, and a record claimed by `--include` but too
shallow is dropped. With `-q`, a diff whose every change was filtered out exits
0 ("no differences" from the gate's point of view), since the gate sees the
kept records only.

## CI (GitHub Actions)

`--fail-on-change` makes the tool CI-friendly: exit code 0 when the two JSON
values are identical, 1 when they differ (with `-q`), 2 when a file fails to
parse, and 3 on a usage error — see [Exit codes](#exit-codes) below. Wire it
into a workflow to fail a pipeline when a rendered artifact drifts from its
committed copy (or any other "two configs should match" check):

```yaml
# .github/workflows/jsondiff.yml
name: jsondiff
on: [push, pull_request]
jobs:
  diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install .
      - name: Fail if rendered.json drifted from committed.json
        run: jsondiff --fail-on-change committed.json rendered.json
```

The exit codes also make it composable in shell pipelines without parsing the
human-readable output — `--compact` emits JSON when you *do* need to inspect
what changed after the gate fails.

### Exit codes

jsondiff uses a fixed, documented exit-code contract so shell logic can branch
on the *kind* of failure without parsing the output:

| code | meaning                                                                 |
| ---- | ----------------------------------------------------------------------- |
| `0`  | the two values are identical (also the code when they differ but `-q` was not given) |
| `1`  | changes were found, with `-q` / `--fail-on-change`                       |
| `2`  | a JSON input failed to parse (line + column reported on stderr)          |
| `3`  | usage error: unknown flag, missing or extra positional, or an invalid `--format` choice |

The 2-vs-3 split is deliberate: a malformed *document* (your data is wrong) is
distinguishable from a malformed *invocation* (you mistyped the command), which
matters in CI where the two call for different fixes. The contract is pinned by
`tests/test_diff.py::test_exit_code_contract_full_matrix`.

Note: `--format` is referenced here because the exit-code-3 path also fires on
an invalid `--format` choice — but `--format` itself is not yet a flag (the
output modes are selected with `-c`/`--compact`, `-s`/`--stats`, and
`--summary`). The reference is kept honest by the `SystemExit` remap in
`__main__.py`: any argparse `_check_value` failure (which calls `sys.exit(2)`
directly, bypassing the error override) is remapped onto code 3.

## Tests

```bash
python -m pytest tests/ -v
```

## License

MIT — see [LICENSE](LICENSE).
