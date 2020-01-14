### Things to be done only once

1. [Fork the repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo#fork-an-example-repository).
2. Clone your forked repo.

```bash
# Using SSH URL
git clone git@github.com:romcal/romcal.git

# Using HTTPS URL
git clone https://github.com/romcal/romcal.git
```

3. By default, the remote repo you clone a repo from, is referenced as `origin`. You can rename it, but don’t have to. However, I suggest to add another remote called `upstream` that would link the upstream repo (`romcal/romcal` in our case). You can do it by the following command:

```bash
# Using SSH URL
git remote add upstream git@github.com:romcal/romcal.git

# Using HTTPS URL
git remote add upstream https://github.com/romcal/romcal.git
```

### Things each time you want to fix an issue

1. Always fetch `origin` and `upstream` (especially `upstream`). Do this a lot, as someone might have committed some new stuff. (This step is a bit unnecessary, as `git pull` does the fetch before pulling.). You can fetch the remote separately or all remotes using one command.

```bash
# Fetch origin (your forked repo)
git fetch
# Or
git fetch origin

# Fetch upstream (romcal/romcal repo)
git fetch upstream

# Fetch all remotes
git fetch --all
```

2. Check out to branch you need to base the changes on (in `romcal` it is `master`) if you are not checked out to that branch already.

```bash
git checkout master
```

3. Do a lot of pull from `upstream` to your local branch and then push to your forked repo. Do this a lot, as someone might have committed some new stuff.

```bash
# Pull from upstream branch called master
git pull upstream master

# Push to remote branch origin/master
git push
# Or
git push origin master
```

4. Create a new branch (so-called feature branch) from that branch and name is something like `fix_#35` or `exaltation` or whatever suits you. I suggest to name them, so you know which branch fixes which issue.

```bash
# Create local branch based upon currently checked out branch
git checkout -b feature_branch_name

# Create local branch based upon master branch (instead of master branch, you can also use a tag or commit hash)
git checkout -b feature_branch_name master

# Create a remote branch on origin based upon currently checked out branch
git push --set-upstream origin feature_branch_name

# If your remote branch already exists, you can use the following command to create a branch and track the specified remote branch
git checkout -b feature_branch_name --track origin/feature_branch_name;
```

5. Do the changes/fixes (only one issue/bug per branch).

6. When you done all the fixes create a commit (there might be more commits, not only one, before you create a PR). Make the commit messages explain what did you change in the particular commit (describe rather _how_ than _what_).

```bash
# Add specific changed files
git add list of files
# Or all changed files
git add --all

# Commit the changes locally
git commit  # This asks you to enter the commit message in the default command-line editor

# Push the new commit from local repo to origin
git push
# Or
git push origin
```
7. Create a PR from that feature branch to `romcal/master`. You can do it in your fork on GitHub website.

8. Sometimes new need to rebase the feature branch over the latest commit (`HEAD`) of `master`). Note that there might be some conflicts you need to fix manually.

```bash
# Checkout the feature branch
git checkout feature_branch_name

# Rebase upon upstream/master
git rebase upstream/master
```

9. Let other contributors review your changes. If they ask you to change some stuff, either do them or communicate why you would rather not.

10. For `romcal` repo: let the maintainer (currently @emangier) do the merges themselves.

11. I suggest that you keep the feature branch until it is either merged upstream or rejected.

### Notes

1. Keep the main branch (`master`) branch in sync with its upstream (i.e. with `romcal/romcal`).

2. Commit messages can contain multiple lines. The first line is the _short description_ (like a commit message title), the rest is something like the commit message _content_. The _content_ is not needed, but it might be helpful when the commit deals with some delicate changes. To create a multiline commit message, you can use either `git commit -m "Subject" -m "Content line 1" -m "Content line 2"` or (I use this on Linux) `git commit -m "$(echo 'Subject\n\nContent line 1\n\nContent line 2"`. I must also note that there must be a blank line between lines, that’s why I have used double newlines (`\n\n`).

3. Occasionally, the maintainer might force-push some commits. We try to prevent this from happening, but when it happens, you need to ‘force-pull’ the `master` branch from `romcal/romcal` repo into `master` of your forked repo and rebase all your forks on top of it ([src](https://stackoverflow.com/a/8888015/3408342)).

  a. Save all you changes (you can either `stash` them or copy somewhere else in you computer).
  b. Check out to `romcal`.
  c. Run `git fetch upstream` to fetch the changes from the `upstream`. Alternatively, you could run `git fetch --all` to fetch from all remotes. Note that you must have added the `upstream` remote before fetching the remote(s), else you would not fetch the changes from `romcal/romcal` repo.
  d. Check out to `master` branch.
  e. Run `git reset --hard upstream/master`.
  f. Run `git push -f` or `git push -f <remote>` where `<remote>` is you forked repo usually named as `origin`. This will force-push the changes to your forked repo.
  g. Then, any branches based on the old version (commit) of `master` should be rebased (`git rebase upstream/master`, where remote is the upstream remote) if you wish (later on) to merge with `master` branch in `romcal/romcal` repo.
  h. Rebase each and every feature branch you have in your forked repo.