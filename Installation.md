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

After running the command, you should see WDS Coding Standards, WordPress Coding Standards, and PHPCS all installed via that directory, and from there, you can complete the steps of configuring the installed paths as described in the PHPCS installation article below.

`The installed coding standards are MySource, PEAR, PSR1, PSR2, Squiz, Zend, WordPress, WordPress-Core, WordPress-Docs, WordPress-Extra, WordPress-VIP and WebDevStudios`

## Alternatively installing files manually (Stand Alone)

You can also clone down WDS-Coding-Standards and WordPress Coding Standards manually by cloning each repository to a directory of our choice, e.g. `~/Utilities`.

## Next, install the things!

- [Installation: PHPCS (PHP Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-PHPCS-(PHP-Linting))
- [Installation: ESLint (JavaScript Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-ESLint-(JavaScript-Linting))
- [Installation: SassLint (SCSS Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-SassLint-(SCSS-Linting))