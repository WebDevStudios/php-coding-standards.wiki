_Draft/WIP_

________________

If you are planning on using `php-coding-standards` and have previously used [WDS-Coding-Standards](https://github.com/WebDevStudios/WDS-Coding-Standards), please follow this guide to upgrade your setup.

_______________

## Remove WDS-Coding-Standards

If you previously installed [WDS-Coding-Standards](https://github.com/WebDevStudios/WDS-Coding-Standards) is deprecated, to uninstall:

```bash
composer global remove webdevstudios/wds-coding-standards
```

This will disable all your JS, PHP, and SASS linting though, so please also see upgrade guides for [js-coding-standards](https://github.com/WebDevStudios/js-coding-standards/wiki/Upgrade-Guide) and [css-coding-standards](https://github.com/WebDevStudios/css-coding-standards/wiki/Upgrade-Guide). You will also need to setup [js-coding-standards](https://github.com/WebDevStudios/js-coding-standards) and [css-coding-standards](https://github.com/WebDevStudios/css-coding-standards).

____________

## Remove `phpcs` if it's installed globally

If you have [phpcs](https://github.com/squizlabs/PHP_CodeSniffer) installed via composer globally, you may want to remove it via:

```bash
composer global remove squizlabs/php_codesniffer
```

Note, you do not need to do this step, e.g. if you are running other standards globally, but it will reduce conflicts when installing. If you _are not_ running any other standards other than WordPress and WebDevStudios, I recommend you follow this step.

You can find out what standards you are using by:

```bash
~/.composer/vendor/bin/phpcs -i
```

Then install using steps found [here](https://github.com/WebDevStudios/php-coding-standards).

__________

## Editor Configuration

If you're coming from WDS-Coding-Standards, you likely have it configured for your global setup. For instance, in Sublime Text 3's `phpcs` package, it looks like this:

```json
      "phpcs": {
          "disable": false,
          "executable": "~/.composer/vendor/bin/phpcs",
          "args": [
              "--standard=WebDevStudios"
          ],
          "excludes": [],
      },
```

You'll want to disable both the `executable` path and your `--standard` setting:

```json
      "phpcs": {
          "disable": false,
          "args": [
          ],
          "excludes": [],
      },
```

This will allow your editor to detect the `phpcs` executable in your project, and use the standard automatically set when you install it.

