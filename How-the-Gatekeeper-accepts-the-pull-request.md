Once a developer has issued a pull request and the code has been reviewed, the gatekeeper ([@mnlevy1981](https://github.com/mnlevy1981)) will handle the final merge onto `master` in github with the following steps:

1. In local checkout, make sure `master` and `branch` to merge are up-to-date with github (`master` comes from NCAR/MARBL, `branch` comes from repository specified in pull request)
    1. Also check to see that `master` has been merged into `branch` (the developer should have done this)
1. Merge `branch` onto `master`
    * Use `git merge branch --no-ff` to force a commit message highlighting the merge (and to keep the branch structure in the git graph); instead of default commit message, copy the first comment from pull request
    * Given (1i), there should not be any conflicts to resolve; the resulting `master` will be indentical to `branch`
1. Sanity checks
    1. `git diff master branch` should not contain any differences
    1. `make clean; make` to ensure library and executable both build
1. delete `branch` (locally)
1. Make new tag (`marbl[X].[Y].[Z]`)
1. Push `master` and `marbl[X].[Y].[Z]` back to github (NCAR/MARBL)
1. Close any tickets addressed by new tag
1. Update [Release Notes](../releases) for the new tag
1. [temporary] Make new SVN tag in CESM dev repo (necessary until CESM users have access to NCAR/MARBL on github)
    1. Make sure you have checked out `master`
    1. Update the ChangeLog with `git log > ChangeLog`
    1. Make sure any new files you have added to git have also been added to SVN (similarly, `svn rm` files that have been deleted from git)
    1. commit to SVN repository
    1. Make new tag (`MARBL[X]_[Y]_[Z]`)


***

Key tags:

1. [marbl0.26.2](https://github.com/NCAR/MARBL/releases/tag/marbl0.26.2): consistently use `git merge --no-ff` to bring branches onto `master`
1. [marbl0.28.6](https://github.com/NCAR/MARBL/releases/tag/marbl0.28.6): consistenyly overwrite the default merge message from `git merge --no-ff`