#### VSCode User Settings Setup
1. Navigate <b>User Settings in macOS</b> ```command + comma(,)``` In Window OR Linux ```ctrl + comma(,)```
2. goto <b>Seattings</b> and find <b>Workbench >>> Settings:Editor</b> and select <b>json</b>
3. scroll down and find <b>Workbench > Settings:Use Split JSON</b> and select <b>checkbox</b>
4. close all tab
5. Again Navigate <b>User Settings in macOS</b> ```command + comma(,)``` In Window OR Linux ```ctrl + comma(,)```
6. Update User Setting
```json
    "editor.formatOnSave": true,
    "[javascript]": {
        "editor.formatOnSave": false
    },
    "eslint.alwaysShowStatus": true,
    "editor.codeActionsOnSave": { "source.fixAll.eslint": true },
    "prettier.disableLanguages": [
        "js"
    ],
    "prettier.singleQuote": true,
    "prettier.semi": true,
    "files.autoSave": "onFocusChange",
    "emmet.includeLanguages": {
        "javascript": "javascriptreact",
        "vue-html": "html"
  },
```

### Prettier and Eslint Setup.
```
npm install prettier eslint-config-prettier eslint-plugin-prettier -D
```

### Prettier Configuration with Git
```
npm install husky lint-staged -D
```

### .env setting
```
npm install --save env-cmd
```

### Update package.json
```json
"scripts": {
    "start": "env-cmd -f .env.development react-scripts start",
    "build": "env-cmd -f .env.production react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "lint-staged": {
    "*.{js, jsx, json, html}": [
      "eslint --fix"
    ],
    "*.{css}": [
      "prettier --write"
    ]
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged"
    }
  },
```
