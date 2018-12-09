# 学習メモ

## 書籍との違い

- Vue CLI 3 の `vue create` で作成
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
- `domain.com` -> `example.com`。`domain.com` は（おそらく）無関係な実在ドメインのため、例としては適切ではない。

### コマンド

| 書籍 | Vue CLI 3 (?) |
|:----|:----|
| `npm run dev` | `npm run serve` |
| `npm run unit` | `npm run test:unit` |
| `npm run e2e` | `npm run test:e2e` |

### テストのアサーション

- `to.include` -> `toContain`
- `to.equal` -> `toEqual`
- `not.to.equal` -> `not.toEqual`
- `expect.assertions(<assert数>)` でテストが実際に実行されて成功したのか検証

#### 書籍版（Sinon）

```javascript
const spy = sinon.spy()
expect(spy.called).to.equal(true)
expect(spy.args[0][0].path).to.equal('/')

const spy2 = sinon.spy()
expect(spy2.called).to.equal(false)

sinon.spy(obj, 'method')
expect(obj.method.called).to.equal(true)
obj.method.restore()

const stub = sinon.stub()
stub.resolves('value')
stub.rejects(new Error('message'))
```

#### Jest版

```javascript
const mock = jest.fn()
expect(mock).toBeCalledWith({ path: '/' })

const mock2 = jest.fn()
expect(mock2).not.toBeCalled()

const spy = jest.spyOn(obj, 'method')
expect(spy).toBeCalled()
spy.mockRestore()

const stub = jest.fn()
stub.mockResolvedValue('value')
stub.mockRejectedValue(new Error('message'))
```

### `KbnLoginForm`

`handleClick()` の実装で `$nextTick` を使用しているが、理由がよくわからない。普通に呼び出すように修正。

```javascript
    handleClick (ev) {
      if (this.disableLoginAction) { return }

      this.progress = true
      this.error = ''
      
      this.onlogin({ email: this.email, password: this.password })
        .catch(err => {
          this.error = err.message
        })
        .then(() => {
          this.progress = false
        })
    }
```

テストは以下のように `onlogin` 結果のPromiseと `$nextTick` の両方の解決後に行えばいい（`onlogin` だけで良さそうに思えたが、`this.progress = false` された後、`$nextTick` を行うまではcomputedプロパティ `disableLoginAction` の更新が行われない？）。

```javascript
        it('resolveされること', (done) => {
          const onloginResult = Promise.resolve()
          onloginStub.mockReturnValueOnce(onloginResult)
          loginForm.find('button').trigger('click')
          onloginResult.then(() => {
            loginForm.vm.$nextTick().then(() => {
              expect(onloginStub).toBeCalledWith({
                email: loginForm.vm.email,
                password: loginForm.vm.password
              })
              expect(loginForm.vm.error).toEqual('')
              expect(loginForm.vm.disableLoginAction).toEqual(false)
              done()
            })
          })
        })
```


```javascript
        it('rejectされること', (done) => {
          const onloginResult = Promise.reject(new Error('login error!'))
          onloginStub.mockReturnValueOnce(onloginResult)
          loginForm.find('button').trigger('click')
          onloginResult.catch(() => {
            loginForm.vm.$nextTick().then(() => {
              expect(onloginStub).toBeCalledWith({
                email: loginForm.vm.email,
                password: loginForm.vm.password
              })
              expect(loginForm.vm.error).toEqual('login error!')
              expect(loginForm.vm.disableLoginAction).toEqual(false)
              done()
            })
          })
        })
```

もしくは[非同期動作のテスト](https://vue-test-utils.vuejs.org/ja/guides/testing-async-components.html)にあるように、 `flush-promises` を使用して以下のようにしてもOK。

```javascript
        it('resolveされること', async () => {
          onloginStub.mockReturnValueOnce(Promise.resolve())
          loginForm.find('button').trigger('click')
          await flushPromises()
          expect(onloginStub).toBeCalledWith({
            email: loginForm.vm.email,
            password: loginForm.vm.password
          })
          expect(loginForm.vm.error).toEqual('')
          expect(loginForm.vm.disableLoginAction).toEqual(false)
        })
```

### loginアクションハンドラ

テストで、Jestでは `inject-loader` が使用できない？ため、[Jestのモック](https://jestjs.io/docs/en/mock-functions#mocking-modules)を使用するよう変更。どうやっているのかわからないが、以下のようにすれば他のモジュールの依存モジュールもモックに置き換えられる。

```javascript
import actions from '@/store/actions'

jest.mock('@/api', () => {
  return {
    Auth: {
      login: jest.fn()
    }
  }
})

// 以降、action.js から import ... from '@/api' でインポートしたモジュールが置き換わっている
```

[jest.mock(moduleName, factory, options)メソッドのドキュメント](https://jestjs.io/docs/en/jest-object#jestmockmodulename-factory-options)には

> Modules that are mocked with jest.mock are mocked only for the file that calls jest.mock. Another file that imports the module will get the original implementation even if it runs after the test file that mocks the module.

とあるのだが、他のファイルでインポートしたものもモックになっているように見える…

## 不明な点

- `dev-server.js` の置き場所
- unit testツール。本では Karma だが、`vue create` では Jest と Mocha+Chai しか選択できない。Jest を選択したがどう影響するか？

## その他遭遇した問題

書籍とは関係ない。

### UnhandledPromiseRejectionWarning

Jestから、未解決のPromiseが残っていると怒られる。`it()` の中をいくら修正しても直らない…

⇨ `beforeEach` の方に間違って `done` を渡してしまっていた。これでもテスト自体は最後まできちんと実行されるのでなかなか気づかなかった。

```
  beforeEach(done => {
    // done が呼ばれていないので UnhandledPromiseRejectionWarning
  }
```

### APIモックが動作しない

`vue.config.js` の `devServer` の設定が何故か全く効かない。記述は以下のようになっていた。

```javascript
const backend = require('./dev-server')

module.export = {
  devServer: {
    before: backend
  }
}
```

もちろん <code>module.export<b>s</b> = {</code> でないと動かない…
