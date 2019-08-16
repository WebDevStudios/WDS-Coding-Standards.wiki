### Install eslint

`npm install -g eslint@5.16.0`

ESLint does not have a _default_ configuration file option, so when running `eslint` you need to
specify the config file located in this repo, `eslintrc.js`, e.g.

`eslint --config=~/path/to/WDS-Coding-Standards/WebDevStudios/eslintrc.js file.js`

Also if you are running eslint globally you need to install `eslint-config-wordpress` globally:

`npm install -g git://git@github.com:WordPress-Coding-Standards/eslint-config-wordpress.git`

_You may need to disable your old jshint package._

### Install our custom eslint package (required)

```bash
cd ~/.composer/vendor && npm install -g "${PWD}/webdevstudios/wds-coding-standards/WebDevStudios/eslint-plugin-webdevstudios"
```

This installs our custom eslint rules.

___________

### VSCode
- Install the [ESLint Extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
- Add the following to your user settings (make sure to update your path to point at your Users directory):

```json
  "eslint.options": {
    "configFile": "/Users/gregrickaby/.composer/vendor/webdevstudios/wds-coding-standards/WebDevStudios/eslint-plugin-webdevstudios/index.js",
    "maxWarnings": "500",
    "ignorePattern": ["/node_modules/*", "*.min.js"]
  },
  "eslint.autoFixOnSave": false,
  "prettier.eslintIntegration": true,
  "[javascript]": {
    "editor.formatOnSave": false,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
```

### Sublime

The [SublimeLinter-contrib-eslint](https://github.com/roadhump/SublimeLinter-eslint) package
can be configured to use our eslint config file by default using the settings for `eslint` below:

``` json
"linters": {
	"eslint": {
		"@disable": false,
		"args": [
			"--config=/Users/path/to/WebDevStudios/eslintrc.js",
			"--no-eslintrc"
		],
		"excludes": []
	},
},
```

### PHPStorm

Setting the eslint file in PHPStorm is easy, but you must have node and the ESLint package installed.
Open up your settings panel and search for eslint, or navigate to the following:
* `Languages & Frameworks > JavScript > Code Quality Tools > ESLint`

![](https://i.gyazo.com/26b54154c5643476cb5164e2147c860f.png)

Now set the configuration file to the file in `WebDevStudios/eslintrc.js`

## ESLint (JavaScript Linting)

ESLint does not have a _default_ configuration file option, so when running `eslint` you need to
specify the config file located in this repo, `eslintrc.js`, e.g.

`eslint --config=~/path/to/WDS-Coding-Standards/WebDevStudios/eslintrc.js file.js`

Also if you are running eslint globally you need to install `eslint-config-wordpress` globally:

`npm install -g eslint-config-wordpress`

_You may need to disable your old jshint package._

### Install our custom eslint package (required)

```bash
cd ~/.composer/vendor && npm install -g "${PWD}/webdevstudios/wds-coding-standards/WebDevStudios/eslint-plugin-webdevstudios"
```

### Sublime

The [SublimeLinter-contrib-eslint](https://github.com/roadhump/SublimeLinter-eslint) package
can be configured to use our eslint config file by default using the settings for `eslint` below:

``` json
"linters": {
	"eslint": {
		"@disable": false,
		"args": [
			"--config=/Users/path/to/WebDevStudios/eslintrc.js",
			"--no-eslintrc"
		],
		"excludes": []
	},
},
```

### Atom

Once you get `linter-eslint` installed, you can tell it to use our custom ruleset using:

![](https://cloudup.com/cq9nwuickFr+?r.png)

You may have to enable this option:

![](https://cloudup.com/c_vUkLklUQE+?r.png)