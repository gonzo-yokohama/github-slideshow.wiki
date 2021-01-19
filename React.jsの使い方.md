# 概要
Reactとは一言で言うとUIを作るためのJavaScript用ライブラリです。
Facebookが開発元でFacebook、Yahoo、ATOM、Airbnbなど、名だたる有名な企業で採用されています。
2020年4月現在の最新バージョンは 16.13.1 です。
MITライセンスで公開されており、商用利用可能です。
JavaScript の中に直接 HTML/XML を記述する JSX という技術を利用しています。
Chrome, Firefox などで動作します。IE8 で一部機能、IE9 で制限付き、IE10 でフル機能がサポートされます。


# メリット
* Declarative(宣言的である)
　　条件と結果が明確にコードに記載されている状態であり、他の人がソースコードを読んでも理解がしやすい仕組みとなっている。
　　その結果、問題点を洗い出しやすくなりデバッグやテストが容易になる。
* Component-Based(コンポーネント指向である)
　　アプリケーションの構成要素を小さい部品(コンポーネント)の集合として考えて設計されているため、
　　状態の管理もしやすく拡張性があるので再利用も容易にできます。
* Learn Once, Write Anywhere(一度の学習で何度でも書ける)
　　Reactを習得するとWebアプリケーションだけでなく他の分野にも適応することができます。
　　例えば、モバイルアプリ開発ではReact NativeというReactの概念を基盤としたクロスプラットフォームが使用できます。
　　簡単なモバイルアプリであればSwiftやJavaを使うことなく、JavaScirptとReactの概念だけで作成することができます。
　　また、同様にVR開発もReact VRというフレームワークで開発することができます。
　　大きな利点としては開発スタイルをReactに統一さえすれば一度の学習で多くの分野で知識を再利用できることです。


# 前提知識
* HTML,Javascriptをある程度理解していること

# 用意している環境
## react-app環境
### アプリのインストール(インストール済なので、不要)
```
$ npx create-react-app my-app
```

### 使い方
1. ファイルのコピー
```
$ cp -R /sample/reactjs/my-app <ユーザー作業領域>/ 
```

2. ソースの作成
```
$ <ユーザー作業領域>/my-app/src
```

3. ジョブの起動
```
$ npm start
```
正常に実行されると、以下のようなメッセージが出る。
```
Compiled successfully!

You can now view my-app in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://172.31.29.89:3000
  
Note that the development build is not optimized.
To create a production build, use npm run build.
```

4. ブラウザから確認
・コンソールに表示されているアドレスは、プライベートアドレスのため、接続できない。
　のみ参照する。

　sshで接続したときのアドレスと、portを指定してブラウザを開く
　　例）
  http://18.183.118.116:3000

## ＪＳＸコンパイル環境
* Babel環境（インストール済）
公式サイトの Setup のページを参考にやります。

とりあえず npm init しておきます。

質問は全部 y で。

```
$ npm init
```
babel をインストール。

```
$ npm install --save-dev babel-cli
$ npm install --save-dev babel-preset-react
$ npm install --save-dev babel-preset-env
```
package.json の 'devDependencies' に 'babel-cli' が追加されてれば OK。

.babelrc
```
{
    "presets": [
        "env",
        "react"
    ]
}
```

package.js
```
  ...
  "devDependencies": {
    "babel-cli": "^6.9.0"
  },
  ...
```
package.json の 'scripts' を下記のように変更します。

package.js
```  ...
  "scripts": {
    "build": "babel src -d lib"
  },
  ...
```
ちなみにこれは 'src' ディレクトリにあるものをまとめてコンパイルして、libディレクトリに出力するという意味。
-d オプションは出力先を指定するオプションです。

これで下記コマンドを叩けば build が走ります。

```
$ npm run build
```
lib/ にファイルが生成されたら OK。


# 参考サイト
https://ja.reactjs.org/
https://qiita.com/tomzoh/items/7fabe7cb57dd96425867
https://www.casleyconsulting.co.jp/blog/engineer/260/
http://www.tohoho-web.com/ex/react.html
https://ja.wikipedia.org/wiki/React
https://html5experts.jp/hokaccha/13301/
https://www.willstyle.co.jp/blog/268/
https://qiita.com/tanaka0325/items/f0d217e4e967286046a0

# 参考書籍
reactビギナーズガイド: コンポーネントベースのフロントエンド開発入門（O'Reilly Japan）
作りながら学ぶReact入門

以上