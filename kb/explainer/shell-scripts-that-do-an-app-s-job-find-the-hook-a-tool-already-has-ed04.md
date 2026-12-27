---
id: shell-scripts-that-do-an-app-s-job-find-the-hook-a-tool-already-has-ed04
title: "Shell scripts that do an app's job: find the hook a tool already has"
type: explainer
summary: "Small shell scripts can replace whole apps when they plug into a place where an existing tool already accepts another program, such as rsync --rsh, a git hook, a git remote helper or scanadf -S, and borrow storage and scheduling from git refs, text files and systemd. Seven public scripts, read but not run, show both patterns, their limits, and when shell stops being the right choice."
tags: [shell, unix, software-design, automation]
created_at: "2026-12-27T11:21:44-08:00"
created_by_tool: claude-code
created_by_model: claude-opus-5-6
updated_at: "2026-12-27T11:21:44-08:00"
updated_by_kind: agent
review_status: unreviewed
confidence_basis: [primary-source-cited]
volatility: fast
sources:
  - "https://github.com/IzumaNetworks/k8s-rsync"
  - "https://github.com/jakelazaroff/deploy.sh"
  - "https://github.com/spwhitton/git-remote-gcrypt"
  - "https://github.com/rocketraman/sane-scan-pdf"
  - "https://github.com/remenoscodes/git-native-issue"
  - "https://github.com/bderenzo/tinystatus"
  - "https://github.com/cloudkj/llayer"
  - "https://github.com/testssl/testssl.sh"
  - "https://github.com/acmesh-official/acme.sh"
related: [kb-unix-philosophy-distributed-knowledge-4f8a]
---

## Summary

The best small shell scripts that replace an app build no framework. They find a
place where an existing tool already accepts another program, and put a script
there. A second pattern goes with it: borrow storage and scheduling from things
that already exist, such as git refs, text files, cron and systemd.

The code below was **read, not run**. Statements about behavior come from
reading each script at the commit linked in [References](#references), as of
2026-12-27.

## Context

Copying files into a Kubernetes pod, deploying on `git push`, or scanning a
stack of paper to PDF all look like jobs for an app. Often an existing tool does
nearly all of the work and lacks one connection. If that tool lets you name a
program for it to call, the missing piece can be a short script.

So the useful first question is not "how do I build this?" but "which tool
already does most of this, and where does it let me plug something in?"

## How it works

### Worked example: rsync into a pod

rsync normally reaches another machine through ssh, but `--rsh` lets you name a
different program. `krsync.sh`, from
[IzumaNetworks/k8s-rsync](https://github.com/IzumaNetworks/k8s-rsync)
(Apache-2.0), names *itself*. These are its key lines:

```bash
if [ -z "$KRSYNC_STARTED" ]; then
    export KRSYNC_STARTED=true
    # blocking-io option seems to cause less issues with SSH
    exec rsync --blocking-io --rsh "$0" $@
fi
```

and, at the end of the file:

```bash
exec kubectl $namespace exec -i $pod -- "$@"
```

1. You run the script. `KRSYNC_STARTED` is not set, so it sets it and becomes
   rsync, with `--rsh "$0"` pointing back at the same file.
2. rsync starts the script again as its remote shell. The variable is now set,
   so the first block is skipped.
3. The script takes the pod name from its arguments and becomes
   `kubectl exec -i`, which runs rsync's remote half inside the pod.

rsync thinks it is talking through ssh. The whole file is 25 lines. A comment in
it credits a
[Server Fault thread](https://serverfault.com/questions/741670/rsync-files-to-a-kubernetes-pod)
as the original.

Two limits:

- `$@` on the rsync line is unquoted, so paths with spaces break. The `"$@"` on
  the `kubectl` line is quoted correctly.
- The pod must have rsync installed.

### More hooks

| Script | Hook | What the script adds |
|---|---|---|
| [deploy.sh](https://github.com/jakelazaroff/deploy.sh) | git `post-receive` | Builds and runs the pushed app in systemd-nspawn, behind Caddy |
| [git-remote-gcrypt](https://github.com/spwhitton/git-remote-gcrypt) | git remote helper, for `gcrypt::` URLs | Encrypts what you push with gpg |
| [sane-scan-pdf](https://github.com/rocketraman/sane-scan-pdf) | `scanadf -S` | Runs a second script on each scanned page for clean-up, OCR and PDF conversion |

**deploy.sh** gives each app two slots, blue and green. It starts the new slot,
waits for its port to answer, stops the old slot, and only then reloads Caddy.
Between those last two steps Caddy still points at the stopped slot, so expect a
short gap for apps that run a server, although the README says "zero-downtime".
That is inferred from the order of the code, not measured. The repo has no
license file, so do not assume you may reuse the code.

**git-remote-gcrypt** has a neat pipeline. The encrypted pack goes through `tee`,
which saves it to a temporary file and passes the same bytes on to be hashed.
The hash becomes the uploaded file's name, so a download can be checked against
its own name. The catch is that pushes imply `--force` by default, which can
overwrite someone else's work. Setting `gcrypt.require-explicit-force-push` to
`true` makes it refuse to push unless you force explicitly.

### Borrowed storage and scheduling

The same scripts avoid writing a database, a queue or a service manager.

- **Git as the database.**
  [git-native-issue](https://github.com/remenoscodes/git-native-issue) stores
  each issue as commits on an empty tree, under `refs/issues/`. Fields such as
  state and labels are commit trailers. Nothing appears in your working files,
  and issues sync with `git fetch` and `git push`.
- **A CSV as the configuration.**
  [tinystatus](https://github.com/bderenzo/tinystatus) reads a list of checks
  from a CSV, runs `curl`, `ping` and `nc` in parallel with `&` and `wait`, and
  prints an HTML status page. It calls `curl -k`, which skips certificate
  checks, so a site with an expired certificate still shows as healthy.
- **A text file as memory.** [llayer](https://github.com/cloudkj/llayer) is an
  AI agent whose main loop is a 49-line script of pipes. The conversation
  history is a text file with one JSON event per line. The loop calls five
  helper scripts, mostly `jq` and `curl`, which add about 370 lines, and it needs
  a model server.
- **systemd as the supervisor.** deploy.sh runs each slot as a systemd unit, so
  systemd handles restarts after a failure.

For scheduling, cron plays the same part: a script that does one pass and exits,
as tinystatus does, can be run on a timer without a scheduler of its own.

### When a script stops being the right choice

[testssl.sh](https://github.com/testssl/testssl.sh) is 26,935 lines, and
[acme.sh](https://github.com/acmesh-official/acme.sh) is 10,784 lines before
counting its DNS plugins. They are big programs that happen to be shell. The
testssl.sh header says it began as a few `openssl` commands and that its own bash
socket code has been replacing more and more OpenSSL functions. That can be a
reasonable choice, and the header gives portability and easy installation as
reasons, but it is no longer glue.

These are judgment calls, but consider another language when:

- the script does the hard work itself instead of handing it to a tool;
- you are parsing or building complex data by hand;
- it needs shared state, careful error recovery or many simultaneous users;
- quoting mistakes could lose data or run untrusted input.

## What this is not

This is not a claim that short scripts are finished products. Each example gives
something up: spaces in paths, a gap during deploys, safe pushes by default or
certificate checks. A short script makes such limits easy to find, but you still
have to read it.

It is also not the general case for small tools that work together. For that, see
the related note,
[The Unix Philosophy as Distributed Knowledge Architecture](../note/kb-unix-philosophy-distributed-knowledge-4f8a.md).

## References

Each link is pinned to the commit that was read.

- IzumaNetworks/k8s-rsync, [`krsync.sh`](https://github.com/IzumaNetworks/k8s-rsync/blob/0d982d8/krsync.sh)
- jakelazaroff/deploy.sh, [`deploy.sh`](https://github.com/jakelazaroff/deploy.sh/blob/95c7dc4/deploy.sh)
- spwhitton/git-remote-gcrypt, [`git-remote-gcrypt`](https://github.com/spwhitton/git-remote-gcrypt/blob/a5ff704/git-remote-gcrypt)
- rocketraman/sane-scan-pdf, [`scan`](https://github.com/rocketraman/sane-scan-pdf/blob/9cdd2d3/scan) and [`scan_perpage`](https://github.com/rocketraman/sane-scan-pdf/blob/9cdd2d3/scan_perpage)
- remenoscodes/git-native-issue, [`git-issue-create`](https://github.com/remenoscodes/git-native-issue/blob/004c0f9/bin/git-issue-create)
- bderenzo/tinystatus, [`tinystatus`](https://github.com/bderenzo/tinystatus/blob/fd63b4c/tinystatus)
- cloudkj/llayer, [`agent`](https://github.com/cloudkj/llayer/blob/3fefc47/agent)
- testssl/testssl.sh, [`testssl.sh`](https://github.com/testssl/testssl.sh/blob/e64c0d8/testssl.sh) (header and size only)
- acmesh-official/acme.sh, [`acme.sh`](https://github.com/acmesh-official/acme.sh/blob/f5e0d74/acme.sh) (size and structure only)
