VS Code can do inline `flow` and `eslint` checks and it's the bees knees and it'll make your life more joyous:

<img width="1245" alt="screenshot 2019-02-13 at 10 15 51 am" src="https://user-images.githubusercontent.com/11539094/52704448-7ced0580-2f78-11e9-92c9-d6d9df9baf97.png">


## Extensions
Get `eslint`, `flow language support` and `jump to alias file` from the extension marketplace.


## Configuration
Use this in your workspace `settings.json` file to get eslint and flow type checking as you save, while preventing VS Code from auto formatting code wrongly.

```jsx
{
  "javascript.format.enable": false,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.alwaysShowStatus": true,
  "flow.useNPMPackagedFlow": true,
  "flow.runOnAllFiles": true,
  "typescript.format.enable": false,
  "typescript.validate.enable": false,
  "javascript.validate.enable": false,
  "jumpToAliasFile.alias": {
    "react": "preact-compat",
    "react-dom": "preact-compat",
    "ophan": "ophan-tracker-js/build/ophan.support"
  }
}
```