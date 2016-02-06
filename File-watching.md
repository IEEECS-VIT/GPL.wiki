> File watching allows you to bind event handlers to a specific action, triggering a predefined set of tasks. This is an important step toward automation, particularly for transpiling and static asset compression. Ensure that you have run `npm install` in the project directory before performing these steps.

* WebStorm: 

https://www.jetbrains.com/webstorm/help/using-file-watchers.html

In the process listed above, use the yuicompressor for both: JS as well as CSS. When specifying a path for the file watcher executable in the configuration dialog box, specify the scope of the file watcher to only watch `public/stylesheets` for CSS, and `public/javascript` for JS. Additionally, specify the path of the `Program` field in the `Edit Watcher` dialog box (Settings -> Tools -> File Watchers) to `$ProjectFileDir$/node_modules/.bin/yuicompressor`

* Atom:

Run `apm install atom-beautifier minify`, and opt to compress static asset files on save via the Settings menu.

* Sublime text: (https://packagecontrol.io/packages/Minify)