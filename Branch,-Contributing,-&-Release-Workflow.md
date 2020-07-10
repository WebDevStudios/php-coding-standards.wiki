For `php-coding-standards`, `js-coding-standards`, and `css-coding-standards` we use this workflow to contribute:

________

If your fix is not a hotfix, follow the below strategy:

1. Branch off `master`
2. Submit PR against `master` (add notes in `README.md` to `Unreleased` section)
3. Merge into `master`
4. Code will go out with that release

## Releases

Releases no longer go into release branches, instead `master` may be dirty and when ready for release:

#### `js-*` Packages

For `js-coding-standards` and `css-coding-standards` run `npm version --no-git-tag-version <tag>` _without a `v` in front of it_, `git tag <tag>; git push --tags`, and run `npm publish`. 

Login to WebDevStudio's packagist.org profile or npmjs.com and update related package settings.

## `master`

`master`, for all packages, may have dirty development only code on them. Since these are public packages on npmjs.com and packagist.org, tags always denote stable code.