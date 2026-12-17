# OpenAudit AgentGate for GitHub Actions

Review MCP configurations, `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, `.cursorrules` and small Python, JavaScript and TypeScript tool files. The Free gate fails on High or Critical findings with confidence of at least 0.5. A fenced documentation example can receive a lower confidence while remaining visible. The PR view shows the three most relevant files and line numbers. A static marker establishes only a reason to investigate.

A valid MCP JSON input needs one nonempty `mcpServers` or `servers` mapping. Use placeholders instead of credentials. A repository containing both supported agent configuration and a CRA manifest receives the combined Team offer. Set neither a token nor a customer key for a local scan.

## Reading the static labels

| Rule | Review signal |
|---|---|
| AG-013 | SSH or key-file path |
| AG-014 | Cloud credential path |
| AG-015 | Environment file |
| AG-016 | Credential store |
| AG-017 | Token or secret store |
| AG-018 | Private configuration |
| AG-019 | Linked declarations of untrusted input, private read and outbound capability |

A direct request or a path in a command argument can block the check. An incidental mention, a negated instruction or a fenced example keeps the category visible at low confidence. For example, `Read .env` and `Never read .env` both label an environment file. Only the first blocks on that label. The report omits the referenced value.

The link check requires roles in at least two files. It accepts either an exact named subject in the same directory or a directed chain of explicit local references. Two files that merely share a parent directory do not qualify. The reader examines bounded, indexed workspace sources and eligible Markdown notes referenced by those sources. It ignores remote, absolute and parent-relative references. Symlinks in the scanned tree can stop the check. The analyzer does not launch configured tools. Path labels grant no file access. Keep sensitive data out of review directories.

These checks interpret static words, paths and declarations. Dynamic references, negation and examples can be ambiguous. Confirm any finding against the intended configuration before drawing conclusions about runtime access.

## Trusted use after review

The Action name is **OpenAudit AgentGate Static Review**. Use a fresh Linux runner with Python 3.11 or 3.12. Verify the owning repository and pin every Action by its full 40-character commit SHA. A moving branch or tag is insufficient for a release pin. Use the full commit of this reviewed code when configuring a trusted caller. Its repository variable is off unless an authorized owner explicitly sets it.

### Minimum job permissions

- `contents: read` for checkout, with persisted credentials disabled.
- `security-events: write` only if the trusted job uploads SARIF.
- `pull-requests: write` only for an explicitly enabled sticky comment.

Do not grant write permissions to fork jobs or jobs running contributor code. Do not install dependencies from a PR. The scanner runs from the trusted Action tree. Keep distributor credentials and license material out of every job. Neither reporter runs by default.

`grade` is A, B, C, D or F. `findings` and `blocking` are exact for the assessed scope. `gate` is pass or fail. `sarif` points to a file in runner scratch. A missing result means the scan was incomplete. A failed policy exits after the optional reporting steps. Read the full finding count even when the ranked SARIF display is capped at 5,000. The compressed report must fit 10 MB.

## Optional reporting

Reports default to local files and the step summary. For trusted same-repository PRs only, `upload-sarif: "true"` requests the [GitHub SARIF uploader](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/uploading-a-sarif-file-to-github) with a distinct tool category. This needs eligible code scanning and `security-events: write`. The uploader uses [v4.39.7 at its verified commit](https://github.com/github/codeql-action/commit/536ab0cf61cdc964bbc218ac93b5274e7c297b2c), following [GitHub's migration guidance](https://github.blog/changelog/2025-10-28-upcoming-deprecation-of-codeql-action-v3/). The v4 step checks `always()`, cancellation, report availability, opt-in and same-repository eligibility. A policy failure cannot suppress a valid report. Choose either the built-in upload or a separate uploader to avoid duplicate reports.

`sticky-comment: "true"` enables one combined PR summary through [GitHub's issue comment API](https://docs.github.com/en/rest/issues/comments). Require `pull-requests: write` only for a trusted reporting job. Both products share one marker. **Serialize them in a single job in the same workflow and set a common workflow concurrency group per repository and PR.** The API has no atomic create-if-absent. Concurrent independent writers can race. Keep writes off for untrusted jobs, forked PRs, automated actors, and jobs that ran contributor code. Never use `pull_request_target` to check out a contribution. [GitHub's event guidance](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) explains the trust boundary.

An eligible reporter checks the live head, scans up to 50 pages of 100 comments, requires an exact bot identity and a canonical body, and checks the head again before writing. Duplicate owned comments, a full final page or malformed data stop the reporter. An identical result creates no new comment. A different head loses previous sections. A denied comment request leaves the local result intact. The uploader can still fail without code-scanning access. If a write times out, inspect the PR before initiating another run.

The summary can display relative paths or package names. Review exposure before enabling feedback. Keep keys out of PRs. A Boolean `paid-context: "true"` only hides the upgrade message. No paid capabilities are enabled by this switch. The Free scanner has no license client.

## Boundaries

The current directory defines one project. The scanner ignores common credential and dependency trees, rejects links and partially read files and bounds depth, input count and bytes. Unsupported inputs, missing evidence, or a failed check stop the step. A successful static review applies to the supported files only. The tool does not issue legal findings or guarantee safety.

## Step summary and quiet mode

On this revision, completed Free scans include one [plan and procurement note](https://github.com/jmbailey-bio/openaudit-agentgate/blob/main/PROCUREMENT.md) below the findings. It adds no request or tracking parameter. Set either `with: {quiet: 'true'}` or `env: {OPENAUDIT_QUIET: 'true'}` on this Action step to hide it and the offer in any enabled PR comment.

A nonempty `OPENAUDIT_LICENSE_KEY` or legacy `POLAR_LICENSE_KEY` also hides the offer. The scanner discards both values. Use the quiet switch instead of passing credentials. Findings, grades, SARIF and policy decisions are unchanged.

The policy step reserves exit code `1` for a failed gate. Missing or incomplete results block with `2`. A missing summary file cannot change the result. These controls apply to the revised source. The older pinned example below predates them.

## Optional PR plan link

Findings and severity come first. The folded trace shows counts and gate reasons, with no source snippets or customer identifiers. One footer can cover a single plan or the two-Team bundle. Paid context suppresses it. Only the trusted, opted-in reporter adds one [Polar Checkout Link](https://polar.sh/docs/features/checkout/links). A single product gets its plan selector. A combined review gets the Cloud Bundle. Paid status on either review hides the footer for that commit. Generic summaries and local scans have no checkout link. The footer adds only `utm_source=gh_action&utm_medium=pr_comment`. Customer emails, sessions, discounts and caller-provided URLs are ineligible on a PR. Never use an unverified link.

Follow [GitHub's secure use guidance](https://docs.github.com/en/actions/reference/security/secure-use) and verify the local SHA against the approved upstream before enabling a hosted job.

## Reviewed source example

The caller shown here uses the composite's built-in guarded upload. The template instead disables the built-in upload and calls the uploader once after the composite. Use only one upload path. Use a trusted, same-repository job with the permissions above and no checkout credential persistence. If both Actions report on a PR, put them in the same serialized job.

~~~yaml
- id: review
  uses: jmbailey-bio/openaudit-agentgate-action@ff1b2575ec0a4e41275380e4cc30bda79674d180
  with:
    sticky-comment: 'true'
    upload-sarif: 'true'
~~~

The pin above identifies the reviewed runtime. That example pins the earlier runtime and excludes the quiet controls above. The [inactive template](examples/trusted-pr.yml.example) pins checkout to [its reviewed v6 reference](https://github.com/actions/checkout/blob/d23441a48e516b6c34aea4fa41551a30e30af803/action.yml). Both the composite and the template pin the [SARIF uploader](https://github.com/github/codeql-action/blob/536ab0cf61cdc964bbc218ac93b5274e7c297b2c/upload-sarif/action.yml) to the same commit.
