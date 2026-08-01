# status.bioconductor.org documentation

Maintainer documentation for the Bioconductor status page.

The top-level [`README.md`](../README.md) explains what the service is and how
to run it locally. Everything here is for maintaining it, changing what it
monitors, or rebuilding it elsewhere.

## Read in this order

| Document | Answers |
|---|---|
| [architecture.md](architecture.md) | Why a serverless status page, and how the incident state machine actually behaves |
| [checks.md](checks.md) | **Adding, changing or removing a monitored service.** Start here for the most common task |
| [deployment.md](deployment.md) | Standing up this repository, or a copy of it, from scratch |
| [operations.md](operations.md) | Maintenance, upgrades, repository growth, manual incidents |
| [troubleshooting.md](troubleshooting.md) | Symptom → cause → fix |
| [security.md](security.md) | What the `PAT` and Slack secrets grant, and why the checks are unauthenticated |
| [examples/](examples/) | Worked examples: adding a check, and a maintenance notice |

## The one thing to know before touching anything

System names are matched **literally** in three places — the check invocation,
`config.yml`, and the `affected:` field of every incident file. A mismatch does
not error. The component simply renders as operational forever while incidents
accumulate under a name nothing points at.

Two such mismatches existed in production before the Q2 2026 pass. See
[checks.md](checks.md#the-three-places-a-system-name-appears).

## Conventions used across the Bioconductor SDG documentation

Every service documented under this grant uses the same layout: `architecture`,
`deployment`, `operations`, `troubleshooting`, `security`, `examples/`. Where a
service needs an extra document, it is called out in the table above —
[checks.md](checks.md) is this repository's.
