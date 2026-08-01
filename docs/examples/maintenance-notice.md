# Example: announcing planned maintenance

Scenario: the main site will be down between 09:00 and 11:00 UTC on
15 August 2026 while storage is migrated, and it should be announced in advance.

## Write the notice

Create `content/issues/2026-08-15-09-00-00_Main_site.md`:

```markdown
---
title: Scheduled maintenance - main site storage migration
date: 2026-08-15 09:00:00
resolved: false
# resolvedWhen:
# Possible severity levels: down, disrupted, notice
severity: notice
affected:
  - Main site
section: issue
---

The main Bioconductor site will be unavailable between 09:00 and 11:00 UTC
on 15 August while package storage is migrated.

Package downloads via `BiocManager::install()` are served separately and are
not affected. The Hubs endpoints are not affected.
```

Then:

```bash
git add content/issues/2026-08-15-09-00-00_Main_site.md
git commit -m "Announce main site maintenance window"
git push
```

The push triggers a rebuild — it touches `content/`, so `paths-ignore` does not
skip it — and the notice appears within a couple of minutes.

## The four things that matter

**`section: issue` is required.** Without it, Hugo does not treat the file as an
incident. There is no error; the file simply does not appear. This is the single
most common mistake with hand-written incidents.

**`severity: notice`** renders as an announcement rather than an outage and does
not mark the component degraded. It is also the severity the automated state
machine ignores — see below.

**`affected:` must match a `name` under `systems:` in `config.yml` exactly.**
Same rule as everywhere else. `Main site`, not `Main Site`.

**Post-dating works.** `config.yml` sets `buildFuture: true`, so an incident
dated in the future is published immediately rather than appearing when its
timestamp arrives. That is what makes advance notice possible — and it means a
typo in the year publishes something odd, so check the date.

## Why `notice` and not `disrupted`

The checks run against `Main site` every five minutes and act on any open
incident they own. Filing planned maintenance as `disrupted` hands it to that
state machine: the next two passing checks would de-escalate and then resolve
your announcement, before the window even opened.

`notice` is invisible to the state machine. The checks leave it alone, and if
the site really does go down during the window they open their own separate
incident alongside it — which is the behaviour you want, because "we planned
this" and "it is currently down" are different statements.

> This is true as of the Q2 2026 pass. Before that, an open notice on a checked
> system caused a Slack post every five minutes, and a *failing* check would
> blank the notice's `severity:` field instead of opening its own incident.

## Closing it afterwards

When the work is done:

```bash
sed -i 's/resolved: false/resolved: true/' content/issues/2026-08-15-09-00-00_Main_site.md
sed -i "s/# resolvedWhen: /resolvedWhen: $(date '+%Y-%m-%d %H:%M:%S')/" content/issues/2026-08-15-09-00-00_Main_site.md
git commit -am "Close main site maintenance notice"
git push
```

Nothing closes a notice automatically. An open notice sits on the page
indefinitely, which is worth remembering — a stale "scheduled maintenance"
banner from three months ago undermines the page more than a missing one would.

## Updating a notice in flight

Edit the file and push. The incident page updates in place and keeps its URL, so
a link shared in advance stays valid. Appending to the body — rather than
rewriting it — reads better for anyone following along:

```markdown
**Update 10:30 UTC:** migration complete, verifying before restoring service.
```
