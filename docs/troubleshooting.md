# Troubleshooting

## The status page is stale

The most important failure mode, because it looks like nothing is wrong. If the
checks stop running, the page keeps showing the last state it knew about —
usually "all operational".

**Check the workflow first**, not the site:

```
Actions → Scheduled checks → most recent run
```

| Symptom | Cause | Fix |
|---|---|---|
| No runs at all for hours | GitHub disabled the schedule (it does this on repositories with no activity for 60 days), or a wider Actions incident | Push any commit to re-enable; check githubstatus.com |
| Runs are red at the checkout or push step | `PAT` expired or was revoked | Rotate it — [security.md](security.md#the-pat-secret) |
| Runs are green but the site has not changed | The Hugo deploy did not trigger | See below |
| Runs are late and irregular | Normal. GitHub's cron is best-effort and delayed under load | Nothing to fix; do not tighten the cron expecting improvement |

## Checks are green but the site is not updating

The checks push to `main`; a separate workflow builds and deploys.

1. **Did the deploy workflow run?** Actions → *Deploy Hugo site to Pages*.
2. **If it did not**, the commit only touched `logs/`, which `paths-ignore`
   deliberately skips. That is correct behaviour for a commit that changed no
   incident. If an incident *was* written and the deploy still did not run,
   check the `paths-ignore` pattern in `hugo.yaml` against what the commit
   actually changed.
3. **If it ran and failed**, read the build log. Almost always Hugo — see below.

## The Hugo build fails

```bash
git submodule update --init --recursive
hugo --gc --minify --destination /tmp/hugo-test
```

| Error | Cause |
|---|---|
| `found no layout file` | The theme submodule is missing. `git submodule update --init --recursive` |
| Template errors mentioning a removed function | Hugo was upgraded past what the theme supports. Pin `HUGO_VERSION` back and see [operations.md](operations.md#upgrading-hugo) |
| SCSS / `TOCSS` errors | Non-extended Hugo. The workflow installs `hugo_extended_*`; locally, `brew install hugo` gives you extended |
| YAML errors pointing at an incident file | A malformed hand-written incident, or an incident whose severity was blanked. See below |

## A component always shows operational, even during an outage

Its name in `config.yml` does not match the name the check emits. cState
intersects each incident's `affected` list with the component `name`, exactly;
a mismatch is silent.

Diagnose:

```bash
bash .github/scripts/verify_system_names.sh
```

Then confirm against the built site — a component with incidents has a page:

```bash
hugo --destination /tmp/hugo-test
ls /tmp/hugo-test/affected/
```

A component whose slug is missing from that listing has never had a matching
incident. If you know it has had outages, the name is wrong.

Fix per [checks.md](checks.md#renaming-a-system).

## A component is stuck showing "disrupted"

Recovery takes **two** consecutive passing checks: `down` → `disrupted` →
resolved. A service that fails again in between never completes the second step,
so a flapping service sits at `disrupted` indefinitely. That is intended — it is
what stops the page oscillating.

If the service is genuinely healthy and it is still stuck:

```bash
grep -l 'resolved: false' content/issues/*.md
```

- **The incident is real and the check is wrong** — the monitored URL changed,
  or the probe is hitting a path that no longer exists. Fix the URL in
  `checks.yaml`; the next passing check advances the state machine.
- **The incident is stale** — close it by hand, per
  [operations.md](operations.md#resolving-a-stuck-incident-by-hand).

## Two incidents open for one component

Should not happen; the state machine keeps at most one. It can arise from a
hand-written incident overlapping an automated one, or from a race between a
delayed run and a retry.

The script updates *all* matching open incidents, so the state stays consistent
— but the page shows both. Close the one you do not want by hand.

## An incident file has `severity:` with no value

Caused by a pre-Q2-2026 bug: when a check failed while a `notice` was open, the
severity rewrite had no replacement value and blanked the field.

```bash
grep -l '^severity:[[:space:]]*$' content/issues/*.md
```

Set the value by hand — `notice` if it was a maintenance announcement, otherwise
`disrupted`. The state machine no longer touches open notices, so this cannot
recur.

## Slack notifications are not arriving

Work down in order:

1. **Are the secrets set?** Missing `SLACK_BOT_TOKEN` or `SLACK_CHANNEL_ID`
   skips the notification steps silently, by design.
2. **Did anything actually change?** Notifications fire on *transitions*, not on
   state. A service that has been down for an hour produces one notification,
   not twelve. Check the run log for `notify=yes`.
3. **Did the "Build Slack payload" step run?** If it was skipped, either
   `notify` was not `yes` or a secret is empty.
4. **Did the Slack step fail?** It is `continue-on-error`, so a failure shows as
   a warning and the job still passes. Common causes: bot not invited to the
   channel, token missing the `chat:write` scope, wrong channel ID.

> If you are looking at a run from before the Q2 2026 pass: notifications never
> worked. The step that read the accumulated message was preceded by a cleanup
> that globbed `/tmp/webchecknotify-*` — which matched the message file — so it
> deleted the message and then failed reading it. The flags and the message now
> use separate prefixes.

## A check reports failure but the service is fine

- **Redirects.** `webcheck` follows them (`-L`) and passes on any `HTTP … 200`
  in the response chain. A service returning 301 → 200 passes; one returning
  a final 403 does not.
- **Non-200 success codes.** A `204` or a `206` fails the check. The probe looks
  for `200` specifically.
- **Blocking by user agent.** `curl`'s default agent is sometimes filtered by a
  CDN or WAF while browsers pass.
- **IPv6.** GitHub runners may resolve differently from you.

Reproduce exactly what the check does:

```bash
curl -s --head -L --request GET '<url>' | grep '^HTTP'
```

## `statscheck` fails but the stats page loads

`statscheck` does not test reachability. It extracts `Data as of …` and fails if
that date is more than 60 hours old. A perfectly healthy page serving stale
numbers is exactly what it is designed to catch — the failure is usually real,
and the problem is upstream in the statistics pipeline.

Verify:

```bash
curl -s 'https://bioconductor.org/packages/stats/bioc/' | grep -oP "Data as of \K[^<]+"
```

## The checks workflow retries many times

`nick-fields/retry` is configured with `max_attempts: 20`. Retries are usually
push contention: a delayed run and a current run both trying to push to `main`.
The `git pull || git reset --hard` at the top of each attempt is what makes
retrying safe.

A run that exhausts all 20 attempts means the push never succeeded — check
`PAT`, and check whether branch protection on `main` is rejecting the push.

## Local `hugo serve` shows no styling

Non-extended Hugo, or a missing theme submodule. Both covered above.
