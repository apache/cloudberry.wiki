GitHub may show:

> This branch cannot be rebased due to conflicts

This typically happens when you have a pull request with more than 100 commits. **This does NOT mean your pull request is broken.** It only affects GitHub’s UI merge method. We can merge via CLI. Assume you have the write access to the target branch.

If the GitHub button is unavailable, you can just merge manually under a clean workdir. In the following branch, we take the `REL_2_STABLE` as the target branch, and `pr-branch` as the PR branch.

## Step 1: Download the Cloudberry Source Files

```bash
git clone git@github.com:apache/cloudberry.git
cd cloudberry
```

## Step 2: Fetch PR Branch

```bash
git fetch origin pull/pr-id/head:pr-branch
git checkout pr-branch
git rebase origin/REL_2_STABLE

git checkout REL_2_STABLE
git pull origin REL_2_STABLE
```

## Step 3: Merge into Release Branch

```bash
git merge pr-branch --no-ff
```

## Step 4: Push to Release Branch

```bash
git push origin REL_2_STABLE
```

# Case

- https://lists.apache.org/thread/w6x45nqpx5gtf6xwn5zxv61lp8ky2ydq
