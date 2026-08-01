# Architecture

## The design in one sentence

A status page with no server: GitHub Actions is the monitoring agent, the git
repository is the database, Hugo is the rendering engine, and GitHub Pages is
the host.

## Why this shape

A status page has an awkward requirement — it has to stay up when everything
else is down. Anything that shares infrastructure with the services it monitors
is worthless at the exact moment it matters.

This design pushes every component onto infrastructure that is independent of
Bioconductor's own:

| Concern | Handled by | Independent of Bioconductor? |
|---|---|---|
| Running the checks | GitHub Actions | yes |
| Storing incident history | git, on GitHub | yes |
| Rendering the page | Hugo, in Actions | yes |
| Serving the page | GitHub Pages | yes |
| Alerting | Slack | yes |

The cost is that the status page depends entirely on GitHub. That is why
`GitHub` is itself listed as a monitored system in `config.yml`, pointing at
githubstatus.com: when the monitoring is down, the page says where to look.

The other consequence is granularity. Checks run on a cron schedule, so
detection is coarse — see [Timing](#timing-and-what-it-means) below.

## Components

### The check script

`.github/scripts/web_check_and_report.sh` runs **one** check and does four
things: probe, update incident state, append to the log, and flag whether
anything changed. The workflow calls it once per monitored URL.

Two check types:

- **`webcheck`** — `curl -s --head -L --request GET <url>`, pass if any
  response line is `HTTP … 200`. Following redirects is deliberate: several
  monitored URLs redirect HTTP to HTTPS.
- **`statscheck`** — fetches the package-download statistics page, extracts
  the `Data as of …` date, and fails if it is more than 60 hours old. This
  checks *freshness*, not reachability: the stats page returns 200 perfectly
  happily while serving month-old numbers. It is the one check that can catch
  a pipeline that has quietly stopped.

Adding a third type means extending the `if/elif` in the script; the contract
is only that it writes `pass` or `fail` to `/tmp/check`.

### The incident state machine

This is the part worth understanding properly. Each system has at most one open
incident at a time, and severity moves in single steps.

```
        check fails                check fails again
  none ─────────────► disrupted ──────────────────► down
                          ▲                          │
                          │      check passes        │
                          └──────────────────────────┘
                          │
                          │ check passes
                          ▼
                       resolved
```

- **First failure** creates `content/issues/<timestamp>_<System>.md` from
  `.github/templates/incident.md` with `severity: disrupted`, `resolved: false`.
- **Second consecutive failure** escalates `disrupted` → `down`.
- **Further failures** change nothing and, importantly, **do not notify** —
  this is what stops a long outage from posting to Slack every five minutes.
- **A pass while `down`** de-escalates to `disrupted`.
- **A pass while `disrupted`** sets `resolved: true` and stamps `resolvedWhen`.

The two-step recovery is the useful subtlety: a service has to pass **twice**,
ten minutes apart, before the incident closes. A flapping service therefore
stays visibly disrupted instead of oscillating between resolved and down.

`severity: notice` exists in cState and is used for manually written
maintenance notices. The checks never produce it.

### Why system names matter so much

cState computes a component's status like this
(`themes/cstate/layouts/partials/index/components.html`):

```go-html-template
{{ $activeComponentIssues := where $active "Params.affected" "intersect" (slice $system.name) }}
```

An exact set intersection between the issue's `affected` list and the
component's `name` in `config.yml`. There is no aliasing, no normalisation, and
no warning when nothing matches — the component just renders as operational
forever, and its uptime bars fetch an `/affected/<slug>/index.json` that Hugo
never generated.

Two instances of this were found and fixed in the Q2 2026 pass:

- `config.yml` declared `Slack invite app` while the check reported
  `Slack app`. Seventeen incidents had accumulated against a component name
  nothing pointed at.
- The ExperimentHub and AnnotationHub probes both reported under `Archive`.
  Those two components could never go red — and worse, three independent checks
  shared one incident state machine, so a passing Archive check would resolve
  an incident that an ExperimentHub failure had opened.

The lesson is in [checks.md](checks.md): changing a system name is a
three-place edit, and getting it wrong fails silently.

### Logs

`logs/<System>.csv` accumulates one row per check per system, newest first:

```csv
DATE,SERVICE,NOTES,STATUS
2026-08-01-00-12-52,Main_site,http://bioconductor.org HTTP/2 200,ok
```

Nothing in the site reads these — uptime bars come from the incident files via
Hugo's `affected` taxonomy. They are an archive, useful for answering "how long
has this been flaky?" with `grep`.

Keeping newest-first costs a full rewrite of the file on every check (`tac`,
append, `tac`). That is why these files are excluded from triggering site
rebuilds, and it is the main driver of repository growth.

### Rendering and deployment

`hugo.yaml` builds and deploys to GitHub Pages on every push to `main` that
touches anything outside `logs/`.

`paths-ignore` matters more than it looks. The checks push every five minutes;
without the exclusion that is roughly 288 rebuilds and deployments a day of a
4000-page site. `paths-ignore` only skips a run when *every* changed path
matches, so a commit that also writes an incident file still deploys — which is
exactly the desired behaviour.

`vercel.json` sets permissive CORS headers on everything. It is there because
cState exposes a read-only JSON API (`/index.json`, `/affected/<system>/index.json`)
that other pages embed. It applies only to a Vercel deployment; the GitHub Pages
deployment ignores it.

## Timing and what it means

| | |
|---|---|
| Check interval | 5 minutes (cron `*/5 * * * *`) |
| Time to first incident | one failed check |
| Time to `down` | two consecutive failures — 10 minutes |
| Time to resolved | two consecutive passes — 10 minutes |
| Statscheck staleness threshold | 60 hours |

**GitHub's scheduled workflows are not punctual.** Cron schedules are
best-effort and are delayed under load, sometimes by many minutes; runs can be
skipped entirely. The five-minute cadence is a ceiling, not a guarantee. The
`concurrency` group (`webchecks`, `cancel-in-progress: false`) means a delayed
run queues rather than overlapping, so a backlog is processed in order rather
than racing over the same files.

This is the honest limitation of the design: it is a public status page, not a
paging system. Detection within minutes, not seconds. For anything needing
tighter guarantees, an external monitor is the right tool.

## Notification flow

1. Each check that produced a *change* writes `/tmp/webcheckflag-<System>` and
   appends its detail to `/tmp/webchecknotify-msg`.
2. After all checks, the workflow globs `/tmp/webcheckflag-*`. Any match sets
   the step output `notify=yes`.
3. A following step builds a JSON payload from the accumulated message.
4. `slackapi/slack-github-action` posts it with `chat.postMessage`.

The flag files and the message file use different prefixes on purpose. They
previously shared the `webchecknotify-` prefix, so the cleanup that followed the
glob deleted the message it had just signalled — the next step then failed
reading it, and no notification ever went out. Any change to this plumbing
should preserve the split.

Notification is best-effort: the Slack step is `continue-on-error`, and the
whole notification path is skipped when the Slack secrets are absent. A fork
without them still records incidents correctly.
