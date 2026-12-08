## Before opening a pull request
1. Open an issue describing the change or fix.
2. Wait for a maintainer to assign it to you.
3. In your PR description, link the issue with a closing keyword:
   `Fixes #123`, `Closes #123` or `Resolves #123` (a colon is also fine,
   as in `Fixes: #123`). The issue must be in the same repository as the PR.

Pull requests that are not linked to an issue assigned to the author
will be closed without review. Issues labelled `maintainers` are not
open for external contributions.

### How the check works
A workflow checks the PR description when the PR is opened or reopened.
It only counts closing keywords. Mentions such as `See #123`, links in
commit messages, or issues linked from the PR sidebar are not counted.

### If your PR was closed
1. Make sure the issue is assigned to you. If it is not, comment on the
   issue and wait for a maintainer to assign it.
2. Edit the PR description so it links the issue with a closing keyword.
3. Reopen the PR. Editing the description alone does not run the check
   again; reopening does. If you cannot reopen it, leave a comment on
   the PR and a maintainer will reopen it.