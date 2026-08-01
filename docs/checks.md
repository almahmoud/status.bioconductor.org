# Adding, changing and removing checks

The most common maintenance task on this repository, and the one with the
sharpest edge: **system names are matched literally and a mismatch fails
silently.**

## The three places a system name appears

A monitored service exists in three files, and all three must agree:

| # | File | What it holds |
|---|---|---|
| 1 | `.github/workflows/checks.yaml` | The `SYSTEMNAME` argument to `web_check_and_report.sh` |
| 2 | `config.yml` | A `name:` under `systems:` |
| 3 | `content/issues/*.md` | The `affected:` list, written automatically from #1 |

cState resolves a component's status by intersecting #3 with #2. If #1 and #2
disagree, incidents pile up under a name no component points at, and the
component renders as permanently operational. Nothing warns you.

Filenames and log paths derive from the name with spaces replaced by
underscores, so `Bioconductor Code Browser` becomes
`logs/Bioconductor_Code_Browser.csv` and
`content/issues/<timestamp>_Bioconductor_Code_Browser.md`.

## Adding a check

### 1. Add the component to `config.yml`

```yaml
  systems:
    # ...
    - name: Package Build System
      description: Nightly package builds
      category: Websites
      link: https://bioconductor.org/checkResults/
```

`category` must match one of the entries under `categories:` earlier in the
file, or the component lands in `Uncategorized`.

### 2. Add the probe to `checks.yaml`

Inside the `command:` block, alongside the others:

```bash
bash .github/scripts/web_check_and_report.sh \
  'webcheck' \
  'https://bioconductor.org/checkResults/' \
  '(Auto-detected) Bioconductor Package Build System Down' \
  'disrupted' \
  'Package Build System'
```

Arguments, in order:

| Position | Meaning | Notes |
|---|---|---|
| 1 | check type | `webcheck` or `statscheck` |
| 2 | URL | Probed with `curl --head -L --request GET` |
| 3 | incident title | Shown on the status page. Prefix `(Auto-detected)` by convention |
| 4 | initial severity | Always `disrupted`; escalation to `down` is automatic |
| 5 | **system name** | **Must equal the `config.yml` name exactly** |

### 3. Verify the names match

```bash
bash .github/scripts/verify_system_names.sh
```

It extracts the system name from every check invocation and every component in
`config.yml`, and exits non-zero if a check reports against a name that is not
declared. A component with no check — `GitHub`, which is just a link to an
external status page — is reported as a note, not an error.

This also runs automatically on pull requests that touch `config.yml` or
`checks.yaml`, via
[`verify.yaml`](../.github/workflows/verify.yaml). It exists precisely because
this class of mistake produces no error anywhere else.

### 4. Confirm the site builds

```bash
hugo serve
```

Open the page and check the new component appears in the right category.

## Removing a check

1. Delete the `web_check_and_report.sh` line from `checks.yaml`.
2. Decide what to do with the component in `config.yml`:
   - **Leave it** if the historical incidents should stay visible. It will show
     operational forever, which is honest for a retired service.
   - **Remove it** to hide it. The incident files remain in `content/issues/`
     and their pages remain reachable, but no component shows them.
3. Leave `logs/<System>.csv` alone. It is history.

## Renaming a system

More invasive than it looks, because the name is embedded in existing incident
files, their filenames, and the log filename. Two options:

**Option A — change `config.yml` only.** Rename the component to match what the
checks already emit. One line, no migration, and every historical incident
immediately attaches correctly. The displayed name changes.

This is what was done for `Slack invite app` → `Slack app` in the Q2 2026 pass.

**Option B — change the check and migrate the history.** Keep the displayed
name and move everything else to it:

```bash
OLD='Slack app';        OLD_S=${OLD// /_}
NEW='Slack invite app'; NEW_S=${NEW// /_}

# 1. checks.yaml: change the fifth argument
# 2. Rewrite the affected: value in existing incidents
sed -i "s/^  - ${OLD}\$/  - ${NEW}/" content/issues/*_${OLD_S}.md
# 3. Rename the incident files (this changes their public URLs)
for f in content/issues/*_${OLD_S}.md; do
  git mv "$f" "${f%_${OLD_S}.md}_${NEW_S}.md"
done
# 4. Rename the log
git mv "logs/${OLD_S}.csv" "logs/${NEW_S}.csv"
# 5. config.yml: nothing to change
```

Step 3 breaks existing links to those incident pages. Prefer Option A unless
the displayed name genuinely matters.

## Changing a monitored URL

Edit the second argument in `checks.yaml`. Nothing else changes — the URL is
recorded in the log's `NOTES` column and in the Slack message, but is not part
of any identity.

Watch for URLs that encode a version. `Archive` currently probes a `3.17` index
page and `ExperimentHub` probes one specific `.gif`. Both are canaries rather
than comprehensive checks: they prove the object store is serving *something*.
When a monitored path is eventually removed upstream, the check starts failing
for a reason that has nothing to do with an outage. Review these at each
release.

## Adding a new check *type*

The script dispatches on `$CHECKTYPE`:

```bash
if [ "$CHECKTYPE" == "webcheck" ]; then
  ...
elif [ "$CHECKTYPE" == "statscheck" ]; then
  ...
else
  echo "ERROR: UNKNOWN CHECK TYPE!!"
  exit 1
fi
```

The contract is narrow: write `pass` or `fail` into `/tmp/check`. Everything
downstream — incident lifecycle, logging, notification — is shared.

`statscheck` is the useful model for a content-based check. It fetches the page,
extracts a date with `grep -oP "Data as of \K[^<]+"`, and compares against now.
A 200 response is not evidence a service is doing its job; if the thing you care
about is freshness or correctness, check that instead.

Note that `statscheck` uses GNU `date -d` and `grep -P`. Both are available on
`ubuntu-latest` runners but not on macOS, which matters if you test locally.

## Manually opening or closing an incident

The checks own the files they create, but nothing stops a human from writing
one. This is how planned maintenance and non-automated outages are announced.

Create `content/issues/2026-08-15-09-00-00_Main_site.md`:

```markdown
---
title: Scheduled maintenance - main site
date: 2026-08-15 09:00:00
resolved: false
# resolvedWhen:
# Possible severity levels: down, disrupted, notice
severity: notice
affected:
  - Main site
section: issue
---

The main site will be unavailable between 09:00 and 11:00 UTC while storage
is migrated. Package downloads are unaffected.
```

Then commit and push to `main`.

Three cautions:

- **`section: issue` is required.** Without it Hugo does not treat the file as
  an incident and it silently does not appear.
- **`severity: notice`** renders as an announcement rather than an outage and
  does not mark the component degraded. Use it for planned work.
- **A manual incident with `severity: disrupted` or `down` and
  `resolved: false` will be picked up by the automated state machine.** The
  next passing check for that system will de-escalate and then resolve it. If
  you want an incident the checks will not touch, use `notice`, or file it
  against a system with no check.

See [examples/](examples/) for a full worked maintenance notice.
