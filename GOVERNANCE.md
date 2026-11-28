# How BIXSO OS is run

BIXSO OS projects are published by **BIXSO** (Thanh Dao Pty Ltd, Australia). We share them to build them **with** the community: we have the ideas, the rules and a lite version of the code, and we want people who know the work to help us get the rules right and take them further.

## The three layers

| Layer | Where | What it is | Who can help |
| --- | --- | --- | --- |
| **Concept** | Each README, `docs/ROADMAP.md`, ideas in issues, [r/BIXSO](https://www.reddit.com/r/BIXSO/) | The problem, the business rules, the data they need, and what is not covered yet | Anyone, including people who don't write code |
| **Lite code** | Each `BIXSO-<Name>-OS` repository, MIT licensed | Plain functions, local files, a command line, a demo and tests | Developers |
| **Product** | A BIXSO app | The full system: accounts, AI, payments, hosting and support | The BIXSO team |

Each OS comes from a real BIXSO product, listed in its README under *Where this comes from*. The products show the rules working in the real world. They are still being built, and so are these projects.

## How decisions are made

- **BIXSO maintains every repository** and makes the final call on scope, core rules and releases. We explain decisions in the issue or pull request.
- **Small changes** (bugs, tests, docs, examples): open a pull request. A maintainer reviews it.
- **Ideas**: open an issue with the *Share an idea* template. We label it `idea`, reply, and if we decide not to do it, we close it with the reason.
- **Changes to a core rule, a role or a data format**: we label the issue `rfc` and keep it open for comments for at least seven days before deciding.
- **Ideas and changes here are also reviewed for the BIXSO product** each OS comes from. When one is used there, we say so in the release notes.

## Response times

We aim to reply to every issue, idea and pull request **within 24 hours** (Australian time), and to review pull requests within a week. If something waits longer, a comment on it is welcome.

## Contributor ladder

| Step | What it looks like |
| --- | --- |
| **User** | You ran a demo. |
| **Reporter** | You opened an issue or shared an idea. |
| **Contributor** | A pull request of yours was merged. You are credited in the release notes. |
| **Regular** | Three or more merged pull requests. We may invite you to review others' work. |
| **Maintainer** | Invited by BIXSO for one OS: you can triage issues and merge pull requests there. BIXSO keeps releases and core rules. |

Good places to start are issues labelled [`good first issue`](https://github.com/search?q=org%3ATHANH-DAO-PTY-LTD+label%3A%22good+first+issue%22+state%3Aopen&type=issues) and [`help wanted`](https://github.com/search?q=org%3ATHANH-DAO-PTY-LTD+label%3A%22help+wanted%22+state%3Aopen&type=issues).

## Licence, names and contributions

- Code is released under the **MIT license**. Each repository also carries an Australian Consumer Law notice.
- The **BIXSO name, the OS names and the logo** are trademarks of Thanh Dao Pty Ltd and are not licensed by MIT. See each repository's `TRADEMARKS.md`.
- Contributions use the **Developer Certificate of Origin**: sign off each commit with `git commit -s`.
- Everyone follows the code of conduct in each repository.

## Security and privacy

- Report vulnerabilities privately through **Report a vulnerability** on the repository, never in a public issue.
- Use **fictional data** everywhere: code, tests, issues and screenshots. We remove anything that looks like real personal or customer data.

## Contact

Questions and conversation: [r/BIXSO](https://www.reddit.com/r/BIXSO/). Work on the code: GitHub issues and pull requests. Help setting a system up for your business: [bixso.ai](https://bixso.ai/?utm_source=github&utm_medium=governance&utm_campaign=bixso-os).
