# Deployment

Standing up this status page from scratch — either rebuilding Bioconductor's,
or adapting it for another project.

There is nothing to provision. The whole system is a GitHub repository with two
workflows, three secrets, and Pages enabled.

## Prerequisites

- A GitHub repository (public, so that Pages and Actions are free).
- Hugo **extended** locally if you want to preview changes. The theme uses SCSS,
  so the non-extended build fails.
- A Slack workspace and bot token, if you want alerting. Optional — everything
  else works without it.

## 1. Get the code

For a Bioconductor rebuild:

```bash
git clone --recursive https://github.com/Bioconductor/status.bioconductor.org
```

For another project, start from upstream and copy the automation:

```bash
git clone --recursive -b master https://github.com/cstate/example.git my-status
cd my-status
# then copy .github/ from this repository - that is the part that is not cState
```

**`--recursive` is not optional.** The cState theme is a submodule. Without it
Hugo builds a site with no templates and does not report an error. If you
already cloned:

```bash
git submodule update --init --recursive
```

## 2. Configure the systems

Edit `config.yml`:

- `title` — shown in the browser tab and meta tags.
- `categories:` — the groupings components appear under.
- `systems:` — one entry per monitored component.

Every `name` under `systems:` must match a check exactly. See
[checks.md](checks.md).

## 3. Configure the checks

Edit the `command:` block in `.github/workflows/checks.yaml` — one
`web_check_and_report.sh` invocation per monitored URL. The argument order and
the name-matching rule are in [checks.md](checks.md#adding-a-check).

Adjust the cron if five minutes is not right for you. Bear in mind GitHub's
scheduled workflows are best-effort and are delayed under load; a tighter
schedule does not buy proportionally tighter detection.

## 4. Repository secrets

| Secret | Required | Purpose |
|---|---|---|
| `PAT` | **yes** | A token the checks workflow uses to push commits to `main` |
| `SLACK_BOT_TOKEN` | no | Bot token for incident notifications |
| `SLACK_CHANNEL_ID` | no | Channel to post into |

### Why `PAT` rather than `GITHUB_TOKEN`

A commit pushed with the automatic `GITHUB_TOKEN` **does not trigger further
workflow runs**. GitHub does this deliberately, to prevent workflows from
looping. Here it would break the whole design: the checks commit an incident
file, and that commit is what is supposed to trigger the Hugo build and deploy.

So the checks workflow pushes with a personal access token instead. See
[security.md](security.md#the-pat-secret) for scoping it as tightly as
possible, and for what to do when it expires.

### Slack

Create a Slack app with the `chat:write` bot scope, install it to the
workspace, invite the bot to the target channel, and store the bot token
(`xoxb-…`) as `SLACK_BOT_TOKEN` and the channel ID as `SLACK_CHANNEL_ID`.

If either is absent the notification steps are skipped and everything else
works. That is deliberate — a fork should not fail because it has no Slack.

## 5. Enable Pages

Repository → Settings → Pages → **Source: GitHub Actions**.

Not "Deploy from a branch". The `hugo.yaml` workflow uploads an artifact and
deploys it; the branch-based mode would try to serve the Hugo *source*.

## 6. Custom domain

Point a CNAME at `<org>.github.io` and set the custom domain in the Pages
settings. GitHub provisions the certificate.

Because `hugo.yaml` builds with
`--baseURL "${{ steps.pages.outputs.base_url }}/"`, the base URL follows
whatever Pages reports. No hard-coded domain to keep in sync.

## 7. First run

Trigger **Scheduled checks** manually from the Actions tab. A successful run:

1. Probes every URL.
2. Commits an updated `logs/<System>.csv` for each.
3. Pushes to `main`.

That push then triggers **Deploy Hugo site to Pages** — but only if the commit
touched something outside `logs/`. On a first run with no incidents, it will
not. Trigger the deploy workflow manually the first time.

## Deploying to Vercel instead

`vercel.json` is here for this. Import the repository, set the build command to
`hugo --gc --minify` and the output directory to `public`, and set the
`HUGO_VERSION` environment variable to match
[`hugo.yaml`](../.github/workflows/hugo.yaml).

The `vercel.json` headers set permissive CORS on everything, so cState's
read-only JSON API (`/index.json`, `/affected/<system>/index.json`) can be
embedded by other pages. GitHub Pages cannot set custom headers, which is the
only functional difference between the two deployments.

`web_check_and_report.sh` emits a `dev.status.bioconductor.org` link in one of
its Slack messages, which is the historical Vercel preview deployment. If you
are not running one, that link will not resolve; it is cosmetic.

## Verifying a deployment

```bash
# The site builds
hugo --gc --minify

# Check names and component names agree
bash .github/scripts/verify_system_names.sh
```

Then, on the deployed site:

- Every component appears under the expected category.
- Clicking a component reaches `/affected/<slug>/` and that page exists.
- `/index.json` returns the component list.

A component whose `/affected/<slug>/` page 404s has either never had an
incident — fine — or has a name mismatch. Cross-check against the list above.
