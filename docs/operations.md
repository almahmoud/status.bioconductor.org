# Operations

Maintenance, upgrades, and the things that need doing on a schedule.

## Component versions

| Component | Pinned in | Current | Notes |
|---|---|---|---|
| Hugo | `HUGO_VERSION` in `hugo.yaml` | `0.151.0` | Extended build required — the theme uses SCSS |
| cState theme | `themes/cstate` submodule | pinned commit | Updated deliberately, never automatically |
| `actions/checkout` | both workflows | `v5` | |
| `nick-fields/retry` | `checks.yaml` | `v4` | |
| `slackapi/slack-github-action` | `checks.yaml` | `v4.0.0` | v1 → v2 was a breaking API change; see below |
| `actions/configure-pages` / `upload-pages-artifact` / `deploy-pages` | `hugo.yaml` | `v5` / `v3` / `v4` | |

### Upgrading Hugo

cState declares a minimum of Hugo 0.80 and no maximum, so a bump is a question
of whether Hugo has removed something the theme still uses. That is worth
checking rather than assuming — this repository holds thousands of incident
pages and a scheduled run is a bad place to discover a template error.

Test against the real content before landing it:

```bash
git submodule update --init --recursive
hugo --gc --minify --destination /tmp/hugo-test
```

Deprecation warnings appear on stderr; a removed feature fails the build
outright. If it is clean, bump `HUGO_VERSION` in
[`hugo.yaml`](../.github/workflows/hugo.yaml).

The Q2 2026 bump from 0.120.2 to 0.151.0 was verified this way: 4181 pages,
clean build, no warnings.

### Upgrading the cState theme

```bash
cd themes/cstate
git fetch origin
git log --oneline HEAD..origin/master     # read what you are taking
git checkout <commit>
cd ../..
hugo --gc --minify --destination /tmp/hugo-test
git add themes/cstate && git commit -m "Update cState theme"
```

Pinning to a commit rather than tracking `master` is deliberate. The theme
supplies every template on the site; an upstream change that alters how
`affected` is matched, or how severities render, would change the meaning of
this page's output. Take those changes when you have time to look at the result.

### The Slack action

`checks.yaml` uses `slackapi/slack-github-action@v4` with
`method: chat.postMessage`. The v1 API this repository previously used
(`channel-id` plus `slack-message`) was removed in v2.

The payload is written to a JSON file by a preceding step rather than being
inlined as YAML. v4 tightened YAML parsing such that continuation lines in a
multi-line string must be indented, and the notification message is multi-line
by nature. JSON via `jq` sidesteps the whole question.

## Repository growth

**This is the maintenance issue that will eventually need a decision.**

The checks commit every five minutes, forever. At the time of writing:

| | |
|---|---|
| Commits | ~84,000 |
| `.git` | ~204 MB |
| `content/issues/` | ~2,070 files, ~8 MB |
| `logs/` | ~7 MB |

Growth is roughly 105,000 commits a year and does not slow down. The
`logs/*.csv` files are the main driver, because keeping newest-first means each
check **rewrites the whole file** rather than appending — so every commit stores
a fresh copy of a file that only grows.

Nothing is broken. Clones are slow, `git log` on a path is slow, and the
trajectory is one way.

Options, in increasing order of disruption:

1. **Append oldest-first instead of newest-first.** Turns each commit's diff
   from a whole-file rewrite into a one-line append. Much the largest win for
   the least disruption; costs a `tac` at read time when a human wants the
   recent entries. This is the change to make first.
2. **Rotate the logs.** Move `logs/*.csv` to `logs/<year>/` annually. Bounds
   the size of any single rewritten file.
3. **Shallow-clone in CI.** The checks workflow needs full history for its
   `git pull`/`reset` dance, but `hugo.yaml`'s `fetch-depth: 0` is only needed
   if templates use git-derived dates. Worth checking whether it can be reduced.
4. **Archive and truncate.** Tag the current head, push the history to an
   archive repository, and start `main` fresh. Effective, disruptive, and
   breaks every existing link to an incident page. A last resort.

Option 1 alone would likely defer the rest for years.

## Site rebuild frequency

`hugo.yaml` has `paths-ignore: ['logs/**']`, so a commit that only touches logs
does not rebuild the site. A commit that also writes an incident file does —
`paths-ignore` only skips a run when *every* changed path matches.

This mattered more than it sounds. The pattern used to be `logs/checks.csv`, a
single combined log that was split into per-service files in `aaf24fa`. The
pattern was never updated, so it stopped matching anything, and every five-minute
commit rebuilt and redeployed a 4000-page site — roughly 288 deployments a day.

If you change the log layout again, check this pattern.

## Scheduled maintenance

### Monthly

- [ ] Confirm the checks workflow is green. A silently failing checks workflow
      means the page is stale, which is worse than the page being down.
- [ ] Look for components stuck in `disrupted`. A service that flaps can be
      left mid-transition. See
      [troubleshooting.md](troubleshooting.md#a-component-is-stuck-showing-disrupted).

### At each Bioconductor release

- [ ] Review version-specific check URLs. `Archive` probes a `3.17` index page
      and `ExperimentHub` probes one specific `.gif`. They are canaries; when
      the path they probe is removed upstream, the check fails for a reason
      unrelated to any outage.
- [ ] Consider whether any newly launched service should be monitored.

### Annually

- [ ] **Rotate `PAT` before it expires.** An expired token stops the checks
      pushing, so the page silently freezes at its last good state. This is the
      single most consequential expiry in the repository — put it in a calendar.
- [ ] Bump Hugo, test as above.
- [ ] Review the theme submodule against upstream.
- [ ] Revisit repository growth against the options above.

## Manual incidents

The checks own the incidents they create, but a human can write one — this is
how planned maintenance is announced. The format, the required `section: issue`
front matter, and the interaction with the automated state machine are covered
in [checks.md](checks.md#manually-opening-or-closing-an-incident), with a
complete worked example in [examples/](examples/).

Short version: use `severity: notice` for anything you do not want the checks
to touch. As of the Q2 2026 pass the state machine ignores open notices
entirely. Before that it did not, with two consequences — a notice caused a
Slack post every five minutes, and a failing check would blank the notice's
severity field instead of opening its own incident.

## Resolving a stuck incident by hand

```bash
# Find it
grep -l 'resolved: false' content/issues/*.md

# Close it
sed -i 's/resolved: false/resolved: true/' content/issues/<file>.md
sed -i "s/# resolvedWhen: /resolvedWhen: $(date '+%Y-%m-%d %H:%M:%S')/" content/issues/<file>.md

git commit -am "Manually resolve stale incident" && git push
```

The `# resolvedWhen:` line is a commented placeholder in the template; the
substitution above uncomments it as it fills it in. If the line has already been
uncommented, edit it directly.

## Testing changes to the check script

`web_check_and_report.sh` uses GNU `sed -i`, `tac`, `date -d` and `grep -P`.
None behave the same on macOS, so test on Linux:

```bash
docker run --rm -v "$PWD:/w" -w /w ubuntu:24.04 \
  bash .github/scripts/web_check_and_report.sh webcheck \
    https://example.com '(Test) Example down' disrupted 'Main site'
```

For state-machine changes, drive it through a full cycle with a stubbed `curl`
that returns a controlled status code: fail, fail, fail, pass, pass, pass, and
check the severity transitions and notification flags at each step. That is how
the notice-handling fix was validated.
