# GitHub commands

Needs an authenticated `gh`. The `{owner}/{repo}` placeholders resolve to the
current repository; for forks or multiple remotes, name the repository explicitly.

## Read the state

```bash
gh pr view "$PR" --json number,url,state,isDraft,baseRefName,headRefName,headRefOid,mergeable,mergeStateStatus,reviewDecision,reviewRequests,latestReviews,autoMergeRequest
gh pr checks "$PR" --required
gh pr checks "$PR"
```

- An empty `reviewDecision` means that no review is required, not that someone
  approved. Check the agreed reviewers in `latestReviews`.
- An approval can be for an older commit. Compare it with the current head when the
  repository does not dismiss stale approvals.
- `mergeable` can be `UNKNOWN` while GitHub computes it. Read it again.
- These fields do not include review threads. This lists the unresolved ones and
  the merge-queue state:

```bash
gh api graphql --paginate -F owner='{owner}' -F repo='{repo}' -F pr="$PR" -f query='
  query($owner:String!, $repo:String!, $pr:Int!, $endCursor:String) {
    repository(owner:$owner, name:$repo) {
      pullRequest(number:$pr) {
        merged
        baseRef { name }
        mergeQueueEntry { state position }
        mergeQueue { id }
        reviewThreads(first:100, after:$endCursor) {
          pageInfo { hasNextPage endCursor }
          nodes { id isResolved path line comments(first:1) { nodes { author { login } body } } }
        }
      }
    }
  }' --jq '.data.repository.pullRequest
    | {merged, base: .baseRef.name, hasQueue: (.mergeQueue != null), queue: .mergeQueueEntry,
       unresolved: [.reviewThreads.nodes[] | select(.isResolved | not)]}'
```

## Push a rebased branch

Pin the lease to the remote head you worked from. A bare `--force-with-lease`
passes after any background fetch, even when someone else has pushed.

```bash
git push --force-with-lease="$BRANCH:$EXPECTED_SHA" origin "$BRANCH"
```

## Merge the bottom PR

Use the [asynchronous merge endpoint](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request-asynchronously).
Do not use `gh pr merge` on a branch with a merge queue: when required checks have
not passed, it enables auto-merge instead of failing.

For a stacked PR, this endpoint also merges every open PR below the target. Pass
only the bottom PR.

```bash
# The branch has a merge queue
gh api -X PUT "repos/{owner}/{repo}/pulls/$PR/merge-async" \
  -f sha="$VERIFIED_SHA" -f merge_action=merge_queue

# No merge queue: use a merge method that the repository allows
gh repo view --json squashMergeAllowed,rebaseMergeAllowed,mergeCommitAllowed
gh api -X PUT "repos/{owner}/{repo}/pulls/$PR/merge-async" \
  -f sha="$VERIFIED_SHA" -f merge_action=direct_merge -f merge_method=squash
```

Never set `bypass_rules`. If more than one method is allowed, follow the
repository's documented or recent practice.

| Response | Meaning |
| --- | --- |
| 202 | Accepted. Branch rules have not been evaluated yet. Keep the `uuid`. |
| 200 | Already merged or already in the queue. Read `status`. |
| 400 | Not mergeable in its current state, such as a draft or closed PR. |
| 409 | A merge request is already pending. Follow the returned `uuid`. |

## Verify landing

```bash
gh api "repos/{owner}/{repo}/pulls/$PR/merge-async/$UUID"
gh pr view "$PR" --json state,mergedAt,mergeCommit
```

`enqueued` is the final result of a queue request and does not change when the PR
merges, so confirm with `gh pr view`. Results expire after 24 hours. If the PR
leaves the queue without merging, read the reason:

```bash
gh api graphql -F owner='{owner}' -F repo='{repo}' -F pr="$PR" -f query='
  query($owner:String!, $repo:String!, $pr:Int!) {
    repository(owner:$owner, name:$repo) {
      pullRequest(number:$pr) {
        timelineItems(last:5, itemTypes:[REMOVED_FROM_MERGE_QUEUE_EVENT]) {
          nodes { ... on RemovedFromMergeQueueEvent { createdAt reason } }
        }
      }
    }
  }'
```

## Restack after a merge

Prefer the stacking tool that the repository already uses. Without one, move only
the next PR's own commits. After a squash merge, a plain rebase replays the merged
commits and causes false conflicts:

```bash
git fetch origin
git rebase --onto "origin/$TRUNK" "$OLD_PARENT_SHA" "$BRANCH"
```

`OLD_PARENT_SHA` is the merged PR's head that this branch was built on. Push with
the pinned lease above, then set the base with `gh pr edit "$PR" --base "$TRUNK"`.
Retarget the dependent PR before you delete the merged branch. Repeat upward: for
each higher PR, use its parent's head from before the rebase as `OLD_PARENT_SHA`,
and its parent's rebased branch in place of `origin/$TRUNK`.
