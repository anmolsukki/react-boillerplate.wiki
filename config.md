## React Js Project Configuration.

#### Extension

1. GitLens
2. Live Server
3. Prettier
4. ES7 React/Redux/GraphQL/React-Native snippets
5. ESLint
6. JavaScript (ES6) code snippets
7. Material Icon Theme
8. vscode-styled-components
9. Bracket Pair Colorizer 2
10. Vscode jsx style

#### Prettier Setup with ESLint

install package

```
npm install prettier eslint-config-prettier eslint-plugin-prettier -D
```

#### VSCode User Settings

Quick Navigation in User Settings in macOS

```
command + comma(,)
```

Quick Navigation in User Settings in Windows or Linux

```
ctrl + comma(,)
```

Now search <b>Seattings</b> and find <b>Workbench > Settings:Editor</b> and select <b>json</b>

after that scroll down and find <b>Workbench > Settings:Use Split JSON</b> and select <b>checkbox</b>

after that press

```
ctrl + comma(,)
```

to open json Users Settings

#### Update User Settings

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

#### Prettier Configuration with Git

```
git init

npm install husky lint-staged -D
```

Then go to <b>package.json</b> and Update file

```json
  "scripts": {
    "start": "env-cmd -f .env.development react-scripts start",
    "build": "env-cmd -f .env.production react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "lint-staged": {
    "*.{js, jsx, json, md, html}": [
      "eslint --fix",
      "git add"
    ],
    "*.{css}": [
      "prettier --write",
      "git add"
    ]
  },
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged"
    }
  },
```
