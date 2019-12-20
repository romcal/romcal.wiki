### Things to be done only once

1. Fork the repo (you’ve done that; this step is required only once).
2. I suggest to have two remotes: `origin` your forked repo and `upstream` the upstream repo (`romcal` in our case).

### Things each time you want to fix an issue

1. Always fetch `origin` and `upstream` (especially `upstream`). Do this a lot, as someone might have committed some new stuff. (This step is a bit unnecessary, as `git pull` does the fetch before pulling.)
2. Check out to branch you need to base the changes on (in `romcal` currently it is `romcal-es6`).
3. Do a lot of pull `upstream`. Do this a lot, as someone might have committed some new stuff.
4. Create a new branch (so-called feature branch) from that branch and name is something like `fix_#35` or `exaltation` or whatever suits you. I suggest to name them, so you know which branch fixes which issue.
5. Do the changes/fixes (only one issue/bug per branch).
6. When you done all the fixes create a commit (there might be more commits, not only one, before you create a PR). Make the commit messages explain what did you change in the particular commit (describe rather _how_ than _what_).
7. Create a PR from that feature branch to `romcal/romcal-es6`. You can do it in your fork on GitHub website.
8. Sometimes new need to rebase the feature branch over the latest commit (`HEAD`) of `romcal-es6`).
9. Let other contributors review your changes. If they ask you to change some stuff, either do them or communicate why you would rather not.
10. For `romcal` repo: let the maintainer (currently @emangier) do the merges themselves.
11. I suggest that you keep the feature branch until it is either merged upstream or rejected.

### Notes

1. Keep the `romcal` and `romcal-es6` branches in sync with their upstreams. You can use `git pull upstream romcal-es6` when checked out to the your forked `romcal-es6`.
2. Commit messages can contain multiple lines. The first line is the _short description_ (like a commit message title), the rest is something like the commit message _content_. The _content_ is not needed, but it might be helpful when the commit deals with some delicate changes. To create a multiline commit message, you can use either `git commit -m "Subject" -m "Content line 1" -m "Content line 2"` or (I use this on Linux) `git commit -m "$(echo 'Subject\n\nContent line 1\n\nContent line 2"`. I must also note that there must be a blank line between lines, that’s why I have used double newlines (`\n\n`).