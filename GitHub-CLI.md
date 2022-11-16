## Installation

Download and execute the installer for your operating system from the [GitHub CLI public webpage](https://cli.github.com/)

* `gh --version `

* `gh --help`

* `gh auth login`

## GitHub CLI in action

> `gh issue create --title "Fix magic8.py error" --body "The code for magic8.py uses the Python random library without importing it. This causes issues during runtime."`

* `gh issue status`

* solve the issue
  * `git checkout -b <issue_branch_name>`
  * `git add .`
  * `git commit -a -m “Comment”`
  * `git push --set-upstream origin <issue_branch_name>`

* `gh pr create`
  * [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) : in **Body** type [keyword] #[issue] → "**Resolve #14** issue by adding header"

