## 書籍との違い

- `vue create` で作成
- 以下はおそらく自動で入るので手動導入は不要？
  - `eslint-plugin-vue`
  - `body-parser`
  - `es6-promise`
    - `@vue/babel-preset-app` では `defaultPolyfills` に `es6.promise` がある
  - `@vue/test-utils`
- `webpack.dev.conf.js` は無い。`devServer` の設定は `vue.config.js`　に書く
  - see: https://github.com/vuejs/vue-cli/tree/dev/docs/config
- `test/e2e/nightwatch.conf.js` は無い。プロジェクトルートに `nightwatch.json`か `nightwatch.config.js` を置くとデフォルト設定とマージされる
  - see: `@vue/cli-plugin-e2e-nightwatch`
- テストのアサーション
  - `to.include` -> `toContain` など

## 不明な点

- `dev-server.js` の置き場所
- unit testツール。本では Karma だが、`vue create` では Jest と Mocha+Chai しか選択できない。Jest を選択したがどう影響するか？
