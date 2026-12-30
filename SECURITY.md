# Security

Report a security or privacy problem in these guidelines or their releases
privately, through GitHub's private vulnerability reporting: open the
repository's **Security** tab on GitHub and choose **Report a vulnerability**.
Members of the department may tell the department head instead. Name the edition
by its tag, and the file and line. Do not report it in public, for example in a
pull request: a public report would publish the problem it reports.

Examples of what to report:

- A guideline that, followed as written, would weaken a security, privacy, or
  permission boundary. The [charter](docs/governance/charter.md#two-kinds-of-authority)
  puts security requirements first in its order of authority.
- A published detail that should not be public, such as personal data, an
  evaluation of a person, an internal host, or a credential.
- A release tag that GitHub does not show as **Verified**, or two Forges serving
  different content for one tag.

These are documented limits, not vulnerabilities:

- The guidelines are written for the department's members and their Agents;
  publishing them does not show that any team follows them.
- [Published history changes only by a recorded exception](openspec/specs/publication/spec.md#requirement-published-history-changes-only-by-a-recorded-exception), and
  [DR-0006](docs/decisions/dr-0006-decided-history-rewrite.md) records the only
  one so far. A detail that was published therefore stays in history after it is
  removed, and counts as exposed.

The department head, who owns these guidelines, and the maintainers they appoint
handle reports on a best-effort basis, with no fixed response time. A fix ships
in a new edition, listed under Security in the [Changelog](CHANGELOG.md);
earlier editions are not patched.
