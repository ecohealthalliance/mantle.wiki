### Git Commits

Commits should be the smallest possible complete implementation of a new feature (or a complete infrastructural change).  Ideally, all tests should be passing after each commit, so that it's possible to revert to any commit in the git log and have a functional app.

Commit messages should start with a capital letter and should concisely summarize the change made in the imperative mood.  They should make sense when taken out of the context of the pull request.

For example: `Add profile link to header` is better than `Added profile link to header` or `Add link`.

### Pull Requests

All code changes should be pushed to a branch, and then a pull request should be made on GitHub.  Once a pull request has been made, notify your fellow developers so they can leave comments and review the pull request.  Once all comments have been addressed and someone else has approved of the pull request, it can be merged.

### Resolving Conflicts

If the branch cannot be automatically merged into master, you need to `rebase` it on master.  
* First, make sure no one else is working on your branch.
* Pull the latest version of master.
* `checkout` your branch and run `git rebase master`.  
* Resolve all conflicts, and then if everything looks good run `git push -f origin YOUR-BRANCH-NAME`