## Extensions
Get `eslint` and `flow language support` from the extension marketplace


## Configuration
Use this `workspace.json` file to get eslint and flow type checking as you save, while preventing VS Code from auto formatting code wrongly.

```jsx
{
  "javascript.format.enable": false,
  "eslint.autoFixOnSave": true,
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