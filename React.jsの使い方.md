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
## Node.js環境
* インストール済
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
$ cd <ユーザー作業領域>
$ git clone  https://github.com/gonzo-yokohama/reactjs_sample.git  

$ cd <ユーザー作業領域>/my-app/src/
$ rm *

・デフォルトソースを使いたいとき
$ cp <ユーザー作業領域>/reactjs_sample/src_sample/src_default/* .

・ファーストステップソースを使いたいとき
$ cp <ユーザー作業領域>/reactjs_sample/src_sample/src_first/* .

・チュートリアルソースを使いたいとき
$ cp <ユーザー作業領域>/reactjs_sample/src_sample/src_tutorial/* .

```

3. ジョブの起動
```
グローバルアドレスの取得
$ curl inet-ip.info
18.181.XX.XXX

ジョブの起動
$ npm start
```
正常に実行されると、以下のようなメッセージが出る。
```
<port8080が使用されているとき>
Would you like to run the app on another port instead? › (Y/n)

You can now view my-app in the browser.

  Local:            http://localhost:8081
  On Your Network:  http://172.31.26.147:8081

Note that the development build is not optimized.
To create a production build, use npm run build.

```

4. ブラウザから確認
* Cloud9で8080の場合  
   PreviewタブのPreview Running Applicationを開く

* Cloud9以外の場合  
   コンソールに表示されているアドレスは、プライベートアドレスのため、接続できない。  
   sshで接続したときのアドレスと、portを指定してブラウザを開く  
  例）  
  http://18.181.XX.XXX:8081


# 参考サイト
## React Top
https://ja.reactjs.org/

## React Tutorial
https://ja.reactjs.org/tutorial/tutorial.html

# 参考書籍
* reactビギナーズガイド: コンポーネントベースのフロントエンド開発入門（O'Reilly Japan）

以上