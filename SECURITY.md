# Security

Report a security or privacy problem in these guidelines privately, through
GitHub's private vulnerability reporting: open the repository's **Security** tab
and choose **Report a vulnerability**. Members of the department may tell the
department head instead. Do not report it in public, for example in a pull
request: a public report repeats what it reports.

Examples of what to report:

- a guideline that, followed as written, would weaken a security, privacy, or
  permission boundary; the [charter](docs/charter.md#two-kinds-of-authority)
  puts security requirements first in its order of authority;
- a published detail that should not be public, such as personal data, an
  evaluation of a person, an internal host, or a credential;
- a release tag that GitHub does not show as **Verified**, or two Forges serving
  different content for one tag.

These are documented limits, not vulnerabilities:

- The guidelines are written for the department's members and their Agents;
  publishing them does not show that any team follows them.
- Published history changes only by the one rewrite that
  [DR-0006](docs/decisions/dr-0006-decided-history-rewrite.md) records, so a
  detail that was published stays in history after it is removed and counts as
  exposed.

A report is handled on a best-effort basis with no fixed response time. A fix
ships in a new edition, listed under Security in the [Changelog](CHANGELOG.md);
earlier editions are not patched.
