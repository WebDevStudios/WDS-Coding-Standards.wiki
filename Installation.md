# Installation

## Composer

### 1) Installing Files via Composer

If you have Composer on your machine, you can install the WDS Coding Standards and all of its dependencies globally by running: 

`composer global require webdevstudios/wds-coding-standards` 

This will pull in the latest tagged release of the WDS Coding Standards, as well as the version of the WordPress Coding Standards and PHP Code Sniffer that it requires. By default, globally-installed Composer packages are stored in your home directory under: 

`~/.composer/vendor`

### 2) To add those standards to your global list:

`cd ~/.composer/vendor && phpcs --config-set installed_paths ${PWD}/wp-coding-standards/wpcs,${PWD}/webdevstudios/wds-coding-standards/WebDevStudios`

### 3) Verify the global standards

Type `phpcs -i`

After running the command, you should see WDS Coding Standards, WordPress Coding Standards:

`The installed coding standards are MySource, PEAR, PSR1, PSR2, Squiz, Zend, WordPress, WordPress-Core, WordPress-Docs, WordPress-Extra, WordPress-VIP and WebDevStudios`

## Stand Alone

Using `git`, you would clone the [WDS Coding Standards](https://github.com/WebDevStudios/WDS-Coding-Standards) and [WordPress Coding Standards](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/tree/master) repositories into a directory of our choice, e.g. `~/Utilities` on your local machine. Then, point PHPCS at those directories...

- [Stand Alone Install: PHPCS (PHP Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-PHPCS-(PHP-Linting))

## Later, install ESLint and SassLint
- [Installation: ESLint (JavaScript Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-ESLint-(JavaScript-Linting))
- [Installation: SassLint (SCSS Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-SassLint-(SCSS-Linting))