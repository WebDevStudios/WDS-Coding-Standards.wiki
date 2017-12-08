## Installing Files via Composer

If you have Composer on your machine, you can install the WDS Coding Standards and all of its dependencies globally by running: 

`composer require global webdevstudios/wds-coding-standards` 

This will pull in the latest tagged release of the WDS Coding Standards, as well as the version of the WordPress Coding Standards and PHP Code Sniffer that it requires. By default, globally-installed Composer packages are stored in your home directory under: 

`~/.composer/vendor`

After running the command, you should see WDS Coding Standards, WordPress Coding Standards, and PHPCS all installed via that directory, and from there, you can complete the steps of configuring the installed paths as described in the PHPCS installation article below.

## Alternatively installing files manually

You can also clone down WDS-Coding-Standards and WordPress Coding Standards manually by cloning each repository to a directory of our choice, e.g. `~/Utilities`.

______________________

* Check if you already have `installed_paths` set by running `phpcs --config-show`

#### Example output

```
$> phpcs --config-show
installed_paths: /home/wpcs
```

### Set your installed standards path(s).

```
phpcs --config-set installed_paths /home/WDS-Coding-Standards,/home/wpcs
```

_It's important to note that you do not want to point `phpcs` to the `WebDevStudios`
folder._

### WordPress Coding Standards

If you already had an installed path, just add that with a comma. Note that
the [WordPress Coding Standards](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards)
should be installed in separately and included in your `installed_paths`. We
simply add WebDevStudios standards in _addition_ to WPCS.

### Confirm your installation is complete

```
$ phpcs -i
The installed coding standards are PSR1, Squiz, MySource, PSR2, Zend, PEAR, PHPCS, WebDevStudios, WordPress-Core, WordPress-VIP, WordPress-Extra, WordPress-Docs and WordPress
```

> Full list of [Configuration Options](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Configuration-Options) over at the PHP_CodeSniffer wiki.

You should, at this point, be able to `phpcs --standard=WebDevStudios` and set
`WebDevStudios` as your standard in your favorite editors.

### Editor Configuration (vim)

There are several `phpcs` plugins for vim, this has been tested with
[joonty/vim-phpqa](https://github.com/joonty/vim-phpqa), but instructions for your plugin of choice shouldn't be much
different. Installation instructions can be found on the project's GitHub page.

To configure the plugin to use WDS's standards, include this in your `~/.vimrc`

```
" Enable the WDS coding standards
let g:phpqa_codesniffer_args = "--standard=WebDevStudios -s"

" Optionally disable the mess detector if you only want sniffing. MD isn't a bad idea, though.
let g:phpqa_messdetector_autorun = 0
let g:phpqa_codesniffer_autorun = 1
```
