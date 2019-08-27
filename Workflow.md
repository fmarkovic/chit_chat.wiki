Upon being assigned an issue, open a branch named: `issue-{issue_number}`. When you first commit to the branch, you should push the commit to the repo and create a PR. Name of PR should be issue-{issue_number}. You should prefix the PR's title with `WIP:` to state that the branch is a work-in-progress and the safeguard will block the branch from being merged. When the PR is ready for review, remove the WIP: prefix and set the label `ready-for-review`. The description of the PR should include a phrase like resolves #<issue-number> (or any other [closing keyword](https://help.github.com/en/articles/closing-issues-using-keywords)), which will close the issue later when this PR is merged into master. Branches should be removed after they are merged.

When you think that you're done with an issue, you should remove the label `ready-for-review` from the PR and set the `ready-for-merge` label to indicate that it's ready for merging.

TL;DR:
1. #{issue number} {Commit summary} <- for commit names
2. {Issue summary} <- for issue names
3. {PR status?}("WIP:" or nothing) {PR summary} <- for PR names
4. Add `resolves #{issue number}` to the PR description
