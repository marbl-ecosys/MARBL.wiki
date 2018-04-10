### Code modifications
1. Fork the NCAR/MARBL repository (github will keep it private)
1. Do all of your work on a branch in your own repository
1. Submit a pull request back to master on NCAR/MARBL

### FIXME comments in the code
1. Before making a new FIXME comment, make sure an issue ticket for the problem you want to address exists (or create a new ticket)
1. Include this ticket number in the FIXME comment

   ```
   ! FIXME #00: Make sure it is easy to figure out what issue ticket
   !            a FIXME in the code refers to
   ```

1. Before closing an issue, grep for the issue number to make sure you cleaned up all instances of the problem.

### Submitting a pull request (proposed)

Make sure your branch is based off of the latest commit to `master`. If `master` has changed since your work began, run

```
$ git rebase -i master
```

To [rebase](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) your branch. Note that rebasing will change your branch in a way that conflicts with any remotes you may have pushed your branch to. In that case, you will need to run

```
$ git push --force
```

If other users are also working with your branch, you should coordinate with them before rebasing and force-pushing. If you have multiple checkouts of your branch, you will need to make sure they are all updated to the new version. If you are not aware of the potential dangers of force-pushing, please reach out to us before running this command. **ONLY FORCE-PUSH TO YOUR PERSONAL FORK OF MARBL; DO NOT FORCE-PUSH TO THE MAIN MARBL DEVELOPMENT REPOSITORY!!!**