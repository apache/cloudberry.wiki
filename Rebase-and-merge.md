GitHub may show:

> This branch cannot be rebased due to conflicts

**This does NOT mean your pull request is broken.** This typically happens when you have a large pull request with more than 100 commits or duplicated histories. It only affects GitHub’s UI merge method. We can merge via CLI. 

> [!Note]
> This workflow requires committer push access.

# Background

For Apache Cloudberry release branches (e.g., REL_2_STABLE), we prefer a controlled and reproducible merge process.

Manual merging allows us to:
- Preserve release branch stability
- Keep CI traceability
- Handle large PRs that GitHub UI cannot rebase automatically

# Assumptions

- Target branch: `REL_2_STABLE`
- PR branch: `pr-branch`
- You have push access to the Apache Cloudberry repository

# Workflow

## Step 1: Download the Cloudberry Source Files

```bash
git clone git@github.com:apache/cloudberry.git
cd cloudberry
```

## Step 2: Fetch PR Branch

```bash
git fetch origin pull/pr-id/head:pr-branch
git checkout pr-branch
```

Rebase PR onto the target branch (Recommended. This rewrites the PR branch history. Resolve conflicts if any.):

```bash
git rebase origin/REL_2_STABLE
```

## Step 3: Pre-check Branch Status

Before proceeding with the manual merge, please verify the purity of your local PR branch and confirm it is based on the latest `origin/REL_2_STABLE`.

Run the following commands to perform the validation:

```bash
# 1. Check for Merge Commits
# Expected output: EMPTY. If any commit IDs are listed, your branch contains merge commits that should be cleaned.
git rev-list --merges origin/REL_2_STABLE..HEAD

# 2. Verify base synchronization with REL_2_STABLE
# Expected output: "rebased on latest REL_2_STABLE"
git merge-base --is-ancestor origin/REL_2_STABLE HEAD && echo "rebased on latest REL_2_STABLE"
```

**Validation Criteria:**

- Command 1: Must return **no output**. This ensures a clean, linear commit history.
- Command 2: Must output **"rebased on latest REL_2_STABLE"**. If there is no output or an error occurs, your branch is behind the remote upstream. You must execute git rebase `origin/REL_2_STABLE` before continuing.

## Step 4: Update the Target Branch

```bash
git checkout REL_2_STABLE
git pull origin REL_2_STABLE
```

## Step 5: Merge the PR into the Release Branch

```bash
git merge --ff-only pr-branch
```

## Step 6: Push to the Release Branch

```bash
git push origin REL_2_STABLE
```

# References

- https://lists.apache.org/thread/w6x45nqpx5gtf6xwn5zxv61lp8ky2ydq
