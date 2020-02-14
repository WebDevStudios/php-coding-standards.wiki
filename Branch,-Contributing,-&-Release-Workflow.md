For `php-coding-standards`, `js-coding-standards`, and `css-coding-standards` we use this workflow to contribute:

________

If your fix is not a hotfix, follow the below strategy:

1. Branch off `master` or choose a `release/*` branch
2. Submit PR against `master` or the release branch you branched off of
3. Merge into `release/*` branch
4. Code will go out with that release

## hotfixes

If it has to go out immediately follow the same process, except for for #3 and #4 merge directly into master and release.

## Releases

All releases should go on a release branch. When ready to release, make sure README/Changelog and version updates are made on the release branch, then merge into `master` and tag with appropriate tag.

#### `js-*` Packages

For `js-coding-standards` and `css-coding-standards` run `npm version --no-git-tag-version <tag>` _without a `v` in front of it_ and run `npm publish`. 

Login to WebDevStudio's packagist.org profile or npmjs.com and update related package.

## `master`

`master` should _always_ contain only the stable code, no code that is in-development. That should be in the release branches. As soon as a release branch makes it into `master` a tag _must_ be added. **Do not merge any branches directly into `master`**.