# Installation

## 1. First, clone the repo to your desired location, e.g. `~/Standards`

### Installing Files via Composer

If you have Composer on your machine, you can install the WDS Coding Standards and all of its dependencies globally by running: 

`composer require global webdevstudios/wds-coding-standards` 

This will pull in the latest tagged release of the WDS Coding Standards, as well as the version of the WordPress Coding Standards and PHP Code Sniffer that it requires. By default, globally-installed Composer packages are stored in your home directory under: 

`~/.composer/vendor`

After running the command, you should see WDS Coding Standards, WordPress Coding Standards, and PHPCS all installed via that directory, and from there, you can complete the steps of configuring the installed paths as described in the PHPCS installation article below.

### Alternatively installing files manually

You can also clone down WDS-Coding-Standards and WordPress Coding Standards manually by cloning each repository to a directory of our choice, e.g. `~/Utilities`.

## 2. Follow the steps below to install different linting in your favorite editor

- [Installation: PHPCS (PHP Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-PHPCS-(PHP-Linting))
- [Installation: ESLint (JavaScript Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-ESLint-(JavaScript-Linting))
- [Installation: SassLint (SCSS Linting)](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Installation:-SassLint-(SCSS-Linting))