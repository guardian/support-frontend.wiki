### Set correct JavaScript version

* `Languages & Frameworks > JavaScript`, select `Flow` from `JavaScript language version dropdown`
* Make sure `Use Flow server for: Type checking` is ticked.
* It should auto-detect path to `Flow package or executable`. If not it should be `[absolute path to project root]/node_modules/flow/bin`

### Set project root for clientside assets
* Right click on `assets` dir in left-hand directory view and click `Mark directory as`, `Sources root`
* You'll need to do this each time you start IntelliJ. If anyone finds a way to make IntelliJ remember this, update this wiki!!

### Imports
These will let auto-import work properly in keeping with the project style
* Check the box in `Preferences > Code Style > Javascript > Use paths relative to the project`
This will get it to use absolute paths for JS imports rather than relative which is consistent with the style of the project
* Preferences > Code Style > Javascript > Spaces tick ES6 import/export braces under Within
* Preferences > Code Style > Javascript > Punctuation choose single quotes always