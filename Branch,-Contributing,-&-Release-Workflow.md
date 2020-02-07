For `php-coding-standards`, `js-coding-standards`, and `css-coding-standards` we use this workflow to contribute:

________

If your fix is not a hotfix, follow the below strategy:

1. Branch off `master` or `release/next`
2. Submit PR against `master` or `release/next`
3. Merge into `release/next`
4. Code will go out with next release

## hotfixes

If it has to go out immediately follow the same process, except for for #3 and #4 merge directly into master and release.

## Releases

All releases should go on a release branch, the most common one will be `release/next` but others may exist for other milestones (except for hotfixes). When ready to release, make sure README/Changelog and version updates are made on the release branch, then merge into `master` and tag with appropriate tag.