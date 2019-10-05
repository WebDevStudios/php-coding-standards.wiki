_Draft/WIP_

________________

If you are planning on using php-coding-standards and have previously used [WDS-Coding-Standards](https://github.com/WebDevStudios/WDS-Coding-Standards), please follow this guide to upgrade your setup.

## Remove WDS-Coding-Standards

If you previously installed [WDS-Coding-Standards](https://github.com/WebDevStudios/WDS-Coding-Standards) is deprecated, to uninstall:

```bash
composer global remove webdevstudios/wds-coding-standards
```

If you are unsure, use `composer global info` and look for `webdevstudios/wds-coding-standards` in the list. If it's there, you should uninstall it.

This will disable all your JS, PHP, and SASS linting. You will also need to setup [js-coding-standards](https://github.com/WebDevStudios/js-coding-standards) and [css-coding-standards](https://github.com/WebDevStudios/css-coding-standards).

## Remove `phpcs` if it's installed globally

If you have [phpcs](https://github.com/squizlabs/PHP_CodeSniffer) installed via composer globally, make sure it is removed via:

```bash
composer global remove squizlabs/php_codesniffer
```

Note, you do not need to do this step, e.g. if you are running other standards globally, but it will reduce conflicts when installing. If you are running any other standards other than WordPress and WebDevStudios, I recommend you follow this step.

You can find out what standards you are using by:

```bash
~/.composer/vendor/bin/phpcs -i
```

___________________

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
          // "executable": "/Users/aubreypwd/.composer/vendor/bin/phpcs",
          "args": [
            // "--standard=WebDevStudios"
          ],
          "excludes": [],
      },
```

This will allow your editor to detect the `phpcs` executable in your project, and use the standard automatically set when you install it.

**Note, specifics of your editor will vary.**