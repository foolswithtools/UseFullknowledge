---
id: decide-first-then-act-split-the-choice-from-the-side-effect-in-scripts-ef37
title: "Decide first, then act: split the choice from the side effect in scripts"
type: explainer
summary: "For scripts that delete or change things, put the choice in code that only returns a list and the side effect in a separate step. The risky choice can then be tested without a cluster, and a dry run is just printing the list. Includes tested Python and shell versions for deleting pods older than 7 days, quick checks for when to split, and the traps: stale lists, missing timezones, empty lists with xargs, and pods that a controller recreates."
tags: [shell, python, software-design, kubernetes]
created_at: "2026-12-27T12:56:21-08:00"
created_by_tool: claude-code
created_by_model: claude-opus-5-6
updated_at: "2026-12-27T12:56:21-08:00"
updated_by_kind: agent
review_status: unreviewed
confidence_basis: [executed-verified, primary-source-cited, model-recall-only]
volatility: slow
sources:
  - "https://docs.python.org/3/library/datetime.html"
  - "https://pubs.opengroup.org/onlinepubs/9799919799/utilities/xargs.html"
  - "https://man7.org/linux/man-pages/man1/xargs.1.html"
  - "https://man.freebsd.org/cgi/man.cgi?query=xargs"
  - "https://kubernetes.io/docs/concepts/overview/working-with-objects/names/"
  - "https://kubernetes.io/docs/reference/kubectl/generated/kubectl_delete/"
  - "https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/"
  - "https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/"
  - "https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/"
  - "https://github.com/kubernetes/apimachinery/blob/master/pkg/apis/meta/v1/types.go"
related:
  - shell-scripts-that-do-an-app-s-job-find-the-hook-a-tool-already-has-ed04
  - kb-unix-philosophy-distributed-knowledge-4f8a
---

## Summary

When a script deletes or changes things, split it in two. **Decide:** code that
only returns a list of what to change. **Act:** a separate step that makes the
change. You can then test the risky choice without a cluster, and a dry run is
just printing the list.

## Context

A clean-up script often picks a target and deletes it in the same loop. The only
way to test the picking is then to let it delete something, or to fake the
cluster. Yet the picking is where a small mistake, such as `<` instead of `>`,
does the most damage.

## How it works

The example is deleting pods older than 7 days. "Older than" means strictly
older, so a pod that is exactly 7 days old stays.

### Python

```python
from datetime import datetime, timedelta, timezone

MAX_AGE = timedelta(days=7)


def expired(pods, now):
    """Decide: return the names to delete. Changes nothing."""
    return [p["name"] for p in pods if now - p["created"] > MAX_AGE]


def delete_all(names, delete):
    """Act: call delete(name) for each name."""
    for name in names:
        delete(name)


now = datetime(2026, 12, 27, 12, 0, 0, tzinfo=timezone.utc)
pods = [
    {"name": "old", "created": now - timedelta(days=8)},
    {"name": "just-over", "created": now - timedelta(days=7, seconds=1)},
    {"name": "exactly-7d", "created": now - timedelta(days=7)},
    {"name": "new", "created": now - timedelta(hours=1)},
]

names = expired(pods, now)
print(names)  # the dry run
assert names == ["old", "just-over"]
assert expired([], now) == []

deleted = []
delete_all(names, deleted.append)  # a stand-in for the real delete call
assert deleted == ["old", "just-over"]
```

`now` is passed in rather than read from the clock inside `expired`. That lets a
test pin the time and check the exact edge.

### Shell

The decide step is a filter: it reads lines and prints names. It takes the
cutoff time as its argument, for the same reason Python takes `now`.

```sh
# Decide: read "name created" lines, print names created before the cutoff.
expired() {
  LC_ALL=C awk -v cutoff="$1" '($2 "") < (cutoff "") { print $1 }'
}

# Act: run the given command once per name. No names, no runs.
act() {
  while IFS= read -r name; do
    "$@" "$name" </dev/null
  done
}

cat > pods.txt <<'EOF'
old 2026-12-19T12:00:00Z
just-over 2026-12-20T11:59:59Z
exactly-7d 2026-12-20T12:00:00Z
new 2026-12-27T11:00:00Z
EOF

expired 2026-12-20T12:00:00Z < pods.txt > doomed.txt
cat doomed.txt                                         # the dry run
act echo kubectl delete pod --ignore-not-found < doomed.txt
```

- Comparing the times as text works only because every one is UTC in the same
  `YYYY-MM-DDTHH:MM:SSZ` form.
- To get a cutoff 7 days back, use `date -u -v-7d +%Y-%m-%dT%H:%M:%SZ` on macOS
  or `date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ` with GNU `date`.
- `act echo kubectl …` only prints the commands. Remove `echo` to make it real.
- The sample covers one namespace. Across several, carry the namespace too,
  because pod names are unique only within one.

### What was run

Both blocks were run as shown on 2026-12-27, on macOS with made-up data: the
Python on 3.9 and 3.13, the shell in bash 3.2 and dash with macOS `awk`. Both picked `old` and
`just-over` and kept `exactly-7d`, and both did nothing with an empty list. The
timezone errors and the `xargs` behavior below were also reproduced. **No
cluster was used**, so the real `kubectl delete` and the Kubernetes behavior
below come from the documentation. The GNU `date` command was not run.

## When to split

Ask three quick questions:

1. **Value or effect?** If one function both works something out and changes
   something, it is a candidate.
2. **Can you test the choice without mocks?** If not, the choice is tangled up
   with the effect.
3. **Will it be retried, or run twice at once?** If so, you need to see which
   part must be safe to repeat. This is common: Kubernetes says a CronJob may
   occasionally create two Jobs for one scheduled time, so
   [Jobs should be idempotent](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/).

## Traps

**The list goes stale.** Things change between deciding and acting. Keep the gap
short, and either re-check each item just before acting or make the act safe to
repeat.

- `--ignore-not-found` makes `kubectl delete`
  [treat a missing pod as success](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_delete/),
  so a repeat run does not fail.
- It does not protect a *new* pod that has
  [reused the name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/).
  Each object has its own UID, and a delete request to the API can carry a
  [UID precondition](https://github.com/kubernetes/apimachinery/blob/master/pkg/apis/meta/v1/types.go).
  To use it, have the decide step return the UID along with the name.

**Python needs a timezone on both times.** Kubernetes creation times are in UTC,
so parse them into times that carry a timezone. `datetime.now()` has none, and
subtracting or ordering the two
[raises `TypeError`](https://docs.python.org/3/library/datetime.html). Use
`datetime.now(timezone.utc)`.

**An empty list must do nothing.** With no input, GNU `xargs`
[runs the command once anyway](https://man7.org/linux/man-pages/man1/xargs.1.html)
unless you pass `-r`, while
[FreeBSD's](https://man.freebsd.org/cgi/man.cgi?query=xargs) and macOS's do not
run it. [POSIX specifies `-r`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/xargs.html),
so pass it if you use `xargs`. The `while read` loop above avoids the question.

**Pods owned by a controller come back.** A ReplicaSet
[replaces pods that are deleted](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/),
and a StatefulSet pod
[keeps its identity](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/),
so its replacement has the same name. Skip pods that have an owner in the decide
step, or change the owner instead.

## When not to split

These are judgment calls:

- The script is a line or two, and a mistake is cheap to undo.
- There is no real choice to test, such as deleting one file you named.
- The check and the change must happen together, such as taking a lock or
  creating a file only if it does not exist. Splitting those adds a race, so use
  the tool's own atomic operation.
- The list is too large to hold or goes stale quickly. Work in small batches,
  deciding and acting on each.

## Related

- [Shell scripts that do an app's job: find the hook a tool already has](./shell-scripts-that-do-an-app-s-job-find-the-hook-a-tool-already-has-ed04.md):
  the act step is often a tool you already have.
- [The Unix Philosophy as Distributed Knowledge Architecture](../note/kb-unix-philosophy-distributed-knowledge-4f8a.md):
  why small programs that pass text along combine well.

The pattern was suggested in an AI chat, and the advice on when to split is
judgment. The linked sources back only the specific facts they are linked to.
