# Various Programsとは
かずなみが開発する便利なツールやプログラムなどを簡易的に利用できるようにしたプログラムです。  
Various ProgramsにはcuiIOとexpressdという２つの形態があり、それらをユーザーが操作することによってプログラムを利用することが出来ます。
  
### [cuiIO](https://github.com/azkazunami36/various-programs/wiki/cuiIO)(テキストベース)
cuiIOとは一言でいえばテキストベースのユーザー入出力をサポートするプログラムで、様々な機能をテキストで利用し、操作することが出来ます。例えば、YouTubeの動画を入手し、保存したい場合はYouTube Downloaderを番号で指定し実行し、使いたい機能で動画の入手と保存を選択します。そのあとはリンクまたはタイトルなどを入力し、保存場所を指定し待機すれば、あとは自動で保存しプログラムが終了します。  

### [expressd](https://github.com/azkazunami36/various-programs/wiki/expressd)(グラフィカルベース)
expressdもまた一言でいうとGUI(Webサイト上)での直感的な操作をサポートし、様々なプログラムと直接連携を取らせたり出来る、とても分かりやすいプログラムです。
テキストベースで立ち上げを行うと、自動的にサイトが利用可能になるため、そのサイトにアクセスする方法を確認し、あとはそのリンクでアクセスすると、デスクトップ画面のようなサイトが表示されます(予定)。様々なアプリがアイコンとして表示され、さらにファイルマネージャー([dataIO](https://github.com/azkazunami36/various-programs/wiki/dataIO))によるフォルダやファイルの管理、ウィンドウプロセスによるマルチタスクとドラッグドロップによる関数アプリケーションの連携、対応している場合は書類の起動や保存、生産や管理などをすることが可能です。

# 使い方
ダウンロードが終わったら、まずは`npm i`を実行してください。実行に必要なプログラムを外部から入手します。その次に`npm run com`を実行してください。実行に必要なプログラムを生成します。この作業は1度きりです。２度目は必要なく、再ダウンロードしない限りこのコマンドは利用しないでも大丈夫です。  
準備は整いました。`node main` でプログラムを開始、`http://localhost`にアクセスすると、[expressd](https://github.com/azkazunami36/various-programs/wiki/expressd)プログラムが利用できます。
使い方が分からない。思ったように動かないという場合、どんな方でもお気軽にIssuesへ。  
日本語でなくても構いません。Google 翻訳で読ませていただきます。

# 開発者向け
僕のコードを編集するうえで気を付けてほしいことを書いておきます。

## クラスの使い方
殆どの場合`await Class.initer()`という構文が目立つと思いますが、これはdataIOの影響です。クラスの初期化をするとき、殆どの場合非同期処理としてfsパッケージが介入しています。そのため、Promise処理をさせるためにiniterという静的な関数を用意しています。dataIOを使ったクラスを作る場合、以下のようにしてください。
```ts
import EventEmitter from "events"
// イベント
interface yourClassEvents {
    ready: [void]
}
// クラスにイベントを定義
declare interface yourClass {
    on<K extends keyof yourClassEvents>(s: K, listener: (...args: yourClassEvents[K]) => any): this
    emit<K extends keyof yourClassEvents>(eventName: K, ...args: yourClassEvents[K]): boolean
}
class yourClass extends EventEmitter {
    constructor() {
        (async () => {
            // 処理
            this.emit("ready", undefined) // 準備完了
        })()
        super() // EventEmitterのため
    }
    static async initer() {
        const yclass = new yourClass()
        await new Promise<void>(resolve => yclass.on("ready", () => resolve())) // 処理が終わるまでawait待機
        return yclass // クラスを返す
    }
}
```
その後は必要な場面(cuiIO、expressdに機能追加する際)に`await yourClass.initer()`と入力することで初期化をスムーズに行うことが出来ます。

## エラーについて
殆どの場合エラーは**内部**で**処理**してください。そして**外部**に**影響しないように**してください。  
これらを行わないだけで、Various Programsは**異常終了しデータが失われる**恐れがあります。  
主にチェックするポイントは以下です。
- イベントリスナー(EventEmitter)内のErrorイベント
  - fs
    - ストリーム(createReadStream, createWriteStream)

上記の要素が含まれたコードは**徹底的**に**確認してください。稀にErrorイベントを受け取らずともエラーが発生しないコードになる場合がありますが、それについては別途エラーキャッチャーなるものが追加される予定ですので、そちらにつながれると思われます。  
しかし、このエラーの対処法も作成者のかずなみが修正をすることがほとんどですので、チェックが抜けていても構いません。エラーが発生した時、即座に修正します。  
この[エラーについて](#エラーについて)で解説したものは、修正がとても簡単です。ぜひエラーが発生し異常終了したらIssuesに報告してください。


## ベータ機能
現在バグが多い、至急で作成した、テストで組んだコード・機能をここにまとめます。
- **WindowSystem**  
現在はまだベータ版です。`localhost`でアクセスすると一番に起動します。主に使える機能は
  - ウィンドウサイズの変更
  - ウィンドウ位置の変更
  - 最大化
  - 閉じる
  - 最小サイズの指定  

となります。
- **FileSend**  
文字通りファイルを送ります。機能としては、ブラウザ上からAPIを利用し、メインプロセスに向けてデータを送信する機能です。  
WindowSystemのウィンドウ内にボタン「ファイル送信」ボタンがあります。それを押すと新しいウィンドウにファイルを選択するためのウィンドウが表示されます。ファイルを選択し送信すると、デフォルト(dataIOで)の`cache/expressd`内に保存されることが多いです。保存場所は`passCache.json`または`pathCache.json`のどちらかに書かれているパスに保存されます。  