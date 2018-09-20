Welcome to the dwv-jqmobile-electron wiki!

# Build from scratch

Prerequisite: a package manager such as [yarn](https://yarnpkg.com) or [npm](https://www.npmjs.com/).

Here are the commands to get the code and create a host specific package.
``` bash
# get the code
git clone https://github.com/ivmartel/dwv-jqmobile-electron.git
# install viewer dependencies
cd dwv-jqmobile-electron/viewer
yarn install --prod
# install package dependencies
cd ..
yarn install
# create package
yarn run package
```

The result can be found in the `build` folder. The packaging is done with [electron-packager](https://www.npmjs.com/package/electron-packager), see its doc for packaging options.

# CLI usage

```
Standalone medical image viewer using dwv. 

Usage: dwv-jqmobile-electron [files] [options]

Options:
  --version   Show version number  [boolean]
  -d, --dev   Run with dev tools   [boolean]
  -h, --help  Show help            [boolean]

Examples:
  dwv-jqmobile-electron file1.dcm file2.dcm
```

# Viewer modifications

The main modification to the original viewer code is the module declaration in the `index.html`.

```html
<!-- Insert this line above script imports  -->
<script>if (typeof module === 'object') {window.module = module; module = undefined;}</script>

<!-- normal script imports etc  -->

<!-- Insert this line after script imports -->
<script>if (window.module) module = window.module;</script>
```
(source: SO [electron-jquery-is-not-defined#37480521](https://stackoverflow.com/questions/32621988/electron-jquery-is-not-defined#37480521))

The service worker registration code (`register-sw.js`) is not loaded (not sure if it is needed in standalone) and the Google and Dropbox loaders are commented out.