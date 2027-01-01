# Profile maintenance

The public [profile README](../README.md) is copied from
`career-record/Profile/README.md` by the profile synchronisation workflow.
Edit that source when changing profile content; independent README edits here
will be overwritten by the next synchronisation. Repository checks and their
configuration are maintained here.

## Local checks

Install [Lychee](https://github.com/lycheeverse/lychee) and
[Gitleaks](https://github.com/gitleaks/gitleaks), then run from the repository root:

```sh
lychee --offline --include-fragments --no-progress README.md .github/CONTRIBUTING.md
gitleaks git --redact --no-banner .
gitleaks dir --redact --no-banner .
git diff --check
```

The CI link check uses Lychee 0.24.2 through its pinned action. It checks local
file targets and heading fragments in Markdown and HTML links. External sites and
email delivery are outside this offline check. Missing or empty input documents
must be corrected rather than ignored.

The Git scan checks committed history; the directory scan also checks changes
that have not been committed. Findings are redacted. These scans detect known
secret patterns, not all confidential information. CI uses Gitleaks 8.30.1;
review this explicit version when updating the scanner action.

## Automated checks

`Profile checks` runs on every push, pull request and manual dispatch, including
Dependabot pull requests and pushes from profile synchronisation. It checks local
links and anchors, commit whitespace, and secrets in the event's commit range.
A manual dispatch scans the available history. The secret-scanning job fetches
the full history and can read pull-request metadata; both jobs have read-only
repository access. Scanning does not post comments or upload reports as artifacts.

Dependabot checks the pinned GitHub Actions weekly on Monday at 08:00
Europe/Warsaw. Version updates are grouped into one pull request, with a limit of
two open version-update pull requests. Updates require review and successful
checks before merging.

After the workflow is published, verify a real run before making its checks
required. Branch rules must also accommodate the existing profile publication
workflow, which pushes the README directly.
