# Forge & Git Read-Only Commands

All inspection in `defend-pr` is strictly read-only. Never run `git checkout`,
`gh pr checkout`, `glab mr checkout`, or any command that mutates the working
tree, stages files, or posts comments.

## GitHub (`gh`)

Works from inside a clone or anywhere by passing `-R owner/repo` parsed from the
PR URL (`https://github.com/<owner>/<repo>/pull/<number>`).

### Metadata, stack refs, linked issues, and CI

```bash
gh pr view "$PR" -R "$REPO" --json \
  number,title,body,state,isDraft,baseRefName,headRefName,headRefOid,baseRefOid,\
  commits,files,closingIssuesReferences,statusCheckRollup,url
```

### Raw diff (incremental against `baseRefName`)

```bash
gh pr diff "$PR" -R "$REPO"
```

### Unresolved review threads

```bash
gh api graphql -f query='
query($owner: String!, $repo: String!, $number: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $number) {
      reviewThreads(first: 100) {
        nodes {
          isResolved
          isOutdated
          path
          line
          comments(first: 20) {
            nodes { author { login } body createdAt url }
          }
        }
      }
    }
  }
}' -F owner="$OWNER" -F repo="$REPO_NAME" -F number="$PR"
```

### Read unmodified surrounding files at `headRefOid` or `baseRefOid` (no checkout)

```bash
gh api "repos/$REPO/contents/$FILE_PATH?ref=$HEAD_SHA" --jq '.content' | base64 -d
```

## GitLab (`glab` / GitLab API / MCP)

Parse `<host>`, `<project_path>` (URL-encoded as `<project_enc>`), and `<iid>`
from `https://<host>/<project_path>/-/merge_requests/<iid>`.

Prefer `glab` when installed and authenticated; fall back to a configured GitLab
MCP server if available.

### Metadata, target/source branches, and pipeline status

```bash
glab api "projects/$PROJECT_ENC/merge_requests/$IID"
glab api "projects/$PROJECT_ENC/merge_requests/$IID/commits"
glab api "projects/$PROJECT_ENC/merge_requests/$IID/pipelines"
```

Key fields: `target_branch`, `source_branch`, `diff_refs.base_sha`,
`diff_refs.head_sha`, `diff_refs.start_sha`, `draft`, `description`,
`head_pipeline.status`.

### Raw diff

```bash
glab api "projects/$PROJECT_ENC/merge_requests/$IID/diffs"
# Or via CLI when in a local clone:
glab mr diff "$IID"
```

### Unresolved discussions

```bash
glab api "projects/$PROJECT_ENC/merge_requests/$IID/discussions"
```

Filter for notes with `resolvable == true && resolved == false`.

### Read unmodified surrounding files at `head_sha` or `base_sha` (no checkout)

```bash
glab api "projects/$PROJECT_ENC/repository/files/$FILE_PATH_ENC/raw?ref=$HEAD_SHA"
```

## Local read-only Git inspection

When in a local clone of the repo, read objects directly from Git without
touching the working tree or switching branches:

```bash
# Fetch a PR ref into FETCH_HEAD without creating/switching local branches
git fetch origin "pull/$PR/head"

# Inspect diff between two SHAs
git diff "$BASE_SHA...$HEAD_SHA"
git diff --stat "$BASE_SHA...$HEAD_SHA"

# Read an unmodified file at a specific commit
git show "$HEAD_SHA:$FILE_PATH"

# Search callers at a specific commit without checkout
git grep -n "symbolName" "$HEAD_SHA" -- src/
```

## Resolving stacked PRs/MRs

Given a list of URLs:

1. Fetch `(id, baseRef, headRef, baseSha, headSha, title)` for every PR/MR.
2. Build directed edges `parent -> child` wherever
   `child.baseRef == parent.headRef`.
3. Topologically sort from the root PR (whose `baseRef` is the repo default
   branch, e.g. `main`, or an external base not in the list) to the leaf.
4. Compute each PR's **incremental delta**:
   - If `child.baseRef == parent.headRef`, the forge's own PR/MR diff is already
     incremental (`parent..child`).
   - If the author opened all PRs against `main` instead of stacking base
     branches (common with manual stacks), compute the incremental delta as
     `git diff "$PARENT_HEAD_SHA..$CHILD_HEAD_SHA"` (or GitHub compare API
     `repos/$REPO/compare/$PARENT_HEAD_SHA...$CHILD_HEAD_SHA`) and flag the
     misconfigured base branch as a `[gap]` before review.
5. Note any disconnected PRs (not connected by branch refs) and ask whether they
   are independent or ordered by convention.
