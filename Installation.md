# Installation

## Composer

### Updating

In your `$HOME` folder run `composer global update` and you should see something like:

```sh
./aubreypwd  〉〉〉$ composer global update
Changed current directory to /Users/aubreypwd/.composer
Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 0 installs, 3 updates, 0 removals
  - Updating squizlabs/php_codesniffer (3.1.1 => 3.2.3): Downloading (100%)
  - Updating wp-coding-standards/wpcs (0.14.0 => 0.14.1): Downloading (100%)
  - Updating webdevstudios/wds-coding-standards (1.1 => 1.1.1): Downloading (100%)
Writing lock file
Generating autoload files
```

__________________________

### 1) Installing Files via Composer

If you have Composer on your machine, you can install the WDS Coding Standards and all of its dependencies globally by running: 

`composer global require webdevstudios/wds-coding-standards` 

This will pull in the latest tagged release of the WDS Coding Standards, as well as the version of the WordPress Coding Standards and PHP Code Sniffer that it requires. By default, globally-installed Composer packages are stored in your home directory under: 

`~/.composer/vendor`

#### Staying Up To Date

You can easily update these standards by typing: `cd ~ && composer update`

### 2) To add those standards to your global list:

`cd ~/.composer/vendor && phpcs --config-set installed_paths ${PWD}/wp-coding-standards/wpcs,${PWD}/webdevstudios/wds-coding-standards/WebDevStudios`

### 3) Verify the global standards

Type `phpcs -i`

After running the command, you should see WDS Coding Standards, WordPress Coding Standards:

`The installed coding standards are MySource, PEAR, PSR1, PSR2, Squiz, Zend, WordPress, WordPress-Core, WordPress-Docs, WordPress-Extra, WordPress-VIP and WebDevStudios`

### 4) Configure Your Editor/IDE

#### VSCode 

- Install the [PHPCS Extension](https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs)
- Add this line to your user settings: `"phpcs.standard": "WebDevStudios"`

#### Sublime Text

- Install the [PHPCS package](https://packagecontrol.io/packages/Phpcs)
- Add these lines to `phpcs.sublime-settings`: 
```json
"phpcs_additional_args": {
        "--standard": "WebDevStudios",
        "-n": ""
},
```
#### PhpStorm/WebStorm/IntelliJ

- Enable PHP Code Sniffer Validation
- Choose "WebDevStudios" from the dropdown
- Click "Apply"

![screenshot](https://dl.dropbox.com/s/31ih63lfccfe32o/Screenshot%202017-12-08%2016.26.07.png?dl=0)

## Stand Alone

Using `git`, you would clone the [WDS Coding Standards](https://github.com/WebDevStudios/WDS-Coding-Standards) and [WordPress Coding Standards](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/tree/master) repositories into a directory of our choice, e.g. `~/Utilities` on your local machine. Then, point PHPCS at those directories...

- [Stand Alone Install: PHPCS (PHP Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-PHPCS-(PHP-Linting))

## Later, install ESLint and SassLint
- [Installation: ESLint (JavaScript Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-ESLint-(JavaScript-Linting))
- [Installation: SassLint (SCSS Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-SassLint-(SCSS-Linting))