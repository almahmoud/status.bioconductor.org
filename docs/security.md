# Security considerations

A status page is a low-value target with one high-value exception: it is a
public statement about Bioconductor's infrastructure, published automatically.
The interesting risks are about **write access to that statement**, not about
data.

## Trust model

- Everything this repository produces is public.
- The checks make **unauthenticated GET requests to public URLs**. No
  credentials reach any monitored service, and none of them can distinguish
  this monitor from an ordinary visitor.
- The only secrets are the ones that let the automation write: a GitHub token
  and a Slack token.

## Secrets

### The `PAT` secret

**Grants.** Push access to this repository, and whatever else the token's scope
allows.

**Why it exists at all.** Commits pushed with the automatic `GITHUB_TOKEN` do
not trigger further workflow runs — GitHub's loop protection. This design
depends on exactly that trigger: the checks commit an incident file, and that
commit is what causes the site to rebuild and deploy. So the checks push with a
personal access token.

**Scope it down.** Use a **fine-grained** personal access token, not a classic
one:

- Repository access: **only** `Bioconductor/status.bioconductor.org`.
- Permissions: `Contents: Read and write`. Nothing else.
- Shortest expiry you are willing to rotate.

A classic `repo`-scoped token grants write access to every repository the owner
can write to. There is no reason for this workflow to hold that.

**It is tied to a person.** If that account loses access, the status page stops
updating. A machine account owned by the project is the more durable option, and
is worth setting up before it becomes urgent.

**Expiry is the real risk**, and it fails quietly: the checks stop pushing, the
site freezes at its last state, and the page keeps confidently reporting
whatever was true when the token died. Diarise the expiry date. See
[operations.md](operations.md#annually).

### `SLACK_BOT_TOKEN`

**Grants.** Whatever scopes the Slack app holds. It needs exactly `chat:write`.

Check what it actually has — Slack apps accumulate scopes. A token with
`channels:history` or `files:read` in a public repository's secret store is
worth more to an attacker than the notification feature is worth to you.

**Handling.** Bot token (`xoxb-`), never a user token (`xoxp-`), which acts as a
person. Rotate through the Slack app config; the old token dies immediately.

### `SLACK_CHANNEL_ID`

Not really a secret — channel IDs are not sensitive — but keeping it out of the
committed workflow means forks do not post into Bioconductor's channel.

## Who can change what the page says

Anyone with write access to this repository can publish an incident, or resolve
one, and it appears on `status.bioconductor.org` within a couple of minutes. It
is worth being explicit that this is the actual control:

- **Repository write access is publication rights** to Bioconductor's public
  status statement.
- **Actions secrets are readable by any workflow in the repository**, so anyone
  who can merge a workflow change can read `PAT` and `SLACK_BOT_TOKEN`.

Two things follow. Require review on `main` if the repository does not already.
And treat a pull request that modifies `.github/` as a credential-scoped change,
not a documentation change — this is the same reason `pull_request_target` and
similar triggers are dangerous, and why neither workflow here uses one.

Both workflows are `schedule` / `push` / `workflow_dispatch` only. **Do not add
a `pull_request` trigger to the checks workflow.** It would run untrusted branch
content with `PAT` in scope.

## The checks themselves

**Unauthenticated by design.** The probes see exactly what a member of the
public sees, which is the right definition of "up" for a public status page. It
also means no credential exists to leak, and no monitored service needs to trust
this repository.

The cost is that the checks cannot see behind authentication. A service that is
up for anonymous users and broken for logged-in ones passes.

**`--head -L` follows redirects.** A monitored URL that is silently redirected —
by a hijacked DNS record, or a misconfigured CDN — is followed to wherever it
now points, and a `200` from an unexpected host passes the check. This is a
theoretical concern for a status page rather than a practical one, but it is
worth knowing that "check passed" means "something returned 200", not "the
expected service returned 200".

**`statscheck` parses fetched content.** `grep -oP "Data as of \K[^<]+"` and
`date -d "$date_string"` run against whatever the page returns. `date -d` on
arbitrary attacker-controlled input is a parser, not a shell — it will fail
rather than execute — but the value is interpolated into the script, so
`statscheck` is only ever pointed at a Bioconductor-controlled page. Do not
point it at a third-party site.

## Incident content is public and permanent

Every incident file is committed and stays in git history. Automated incidents
contain a URL, a timestamp, and a template sentence — nothing sensitive.

**Hand-written incidents are where care is needed.** A maintenance notice
explaining *why* a service is down can disclose more than intended: an
unpatched version, an expired credential, a specific host. Write them the way
you would write a public tweet, because that is what they are. Removing one
later means rewriting history, not deleting a file.

## Dependencies

The theme is a git submodule pinned to a commit, which is the right posture: an
upstream change cannot alter this site until someone moves the pin. See
[operations.md](operations.md#upgrading-the-cstate-theme).

Actions are pinned to major version tags (`@v5`), which is mutable — the tag
moves as the action is updated. Pinning to a commit SHA would be stricter, at
the cost of never receiving a security fix without a manual bump. For a
repository whose secrets are a scoped contents-write token and a `chat:write`
Slack token, major-version tags are a reasonable balance. If `PAT` is ever
broadened, revisit that.

## Reporting a vulnerability

Do not open a public issue — this repository is a public status page. Contact
the Bioconductor core team through the project's security contact.
