# Example: monitoring a new service

Scenario: Bioconductor has launched `https://webr.bioconductor.org` and it
should appear on the status page.

## 1. Decide the component name

Pick it once and use it verbatim in both places. Anything human-readable works;
it becomes the label on the page and the URL slug (`WebR Binaries` →
`/affected/webr-binaries/`).

For this example: **`WebR Binaries`**.

## 2. Add the component to `config.yml`

Under `systems:`, in the position you want it displayed:

```yaml
    - name: WebR Binaries
      description: WebAssembly builds of Bioconductor packages
      category: Websites
      link: https://webr.bioconductor.org
```

`category` must match an entry under `categories:` earlier in the file
(`Websites`, `External`, …) or the component lands in `Uncategorized`.

## 3. Add the probe to `checks.yaml`

In the `command:` block, after the existing checks:

```bash
bash .github/scripts/web_check_and_report.sh \
  'webcheck' \
  'https://webr.bioconductor.org/3.23/index.html' \
  '(Auto-detected) Bioconductor WebR Binaries Down' \
  'disrupted' \
  'WebR Binaries'
```

Two decisions worth making deliberately:

- **Probe something specific.** `https://webr.bioconductor.org/` might be served
  by the CDN even when the content behind it is gone. An index page for a real
  release is better evidence that the service is doing its job.
- **A version in the URL is a maintenance commitment.** When `3.23` is
  eventually removed, this check starts failing for a reason unrelated to any
  outage. Add it to the release checklist in
  [operations.md](../operations.md#at-each-bioconductor-release).

## 4. Verify the names match

This is the step that gets skipped and causes the silent failure described in
[checks.md](../checks.md).

```bash
bash .github/scripts/verify_system_names.sh
```

`WebR Binaries` must appear in **both** lists. `GitHub` appearing only under
components is expected — it is an external link with no check.

The same script runs on any pull request touching `config.yml` or
`checks.yaml`, so a mismatch is caught even if you skip this step.

## 5. Check the probe actually passes

Run exactly what the check runs:

```bash
curl -s --head -L --request GET 'https://webr.bioconductor.org/3.23/index.html' \
  | grep '^HTTP'
```

You want a `200` somewhere in the chain. If you see a `403` or a `301` to
somewhere unexpected, fix that before committing — otherwise your first check
run opens an incident.

## 6. Build locally

```bash
hugo serve
```

Confirm the component appears under the right category and shows as operational.

## 7. Commit

```bash
git add config.yml .github/workflows/checks.yaml
git commit -m "Monitor WebR binaries service"
git push
```

The next scheduled run picks it up. To see it immediately, trigger
**Scheduled checks** manually from the Actions tab.

## 8. Confirm the first run

In the run log, look for the new URL being probed and a
`logs/WebR_Binaries.csv` being created. After the run, on the deployed site:

- the component is listed;
- `/affected/webr-binaries/` exists **once it has had an incident** — before
  that it legitimately 404s, exactly like `GitHub` does today.

## Removing it later

Delete the `web_check_and_report.sh` line. Then decide whether to keep the
component in `config.yml`:

- **Keep it** to leave the historical incidents visible. It will show
  operational forever, which is an honest representation of a retired service.
- **Remove it** to hide it. The incident files stay in `content/issues/` and
  their pages stay reachable; nothing displays them.

Leave `logs/WebR_Binaries.csv` alone either way. It is history.
