# dataIO
dataIOはVarious Programsのデータ管理において重要な部分となります。例えば、Various Programs内でのみ利用するデータなどを保存する際、全てルートフォルダに保存してしまっては、容量を圧迫する原因となります。そこでdataIOを利用すると、全てのデータを任意の場所に保存することが可能です。

このdataIOは実際にデータを保存したり読み込んだりするわけではありません。ただパス先の管理や状態を自動で確認し情報収集、保存すべき場所に保存させるためのパスを作成、提供するだけです。そのため、データの読み込みや書き込みの時、fsモジュールは必須になります。

そして、dataIOクラスを読み込むと自動的にルートパスに１行だけが書かれたファイル「passCache.json」が保存されます。そこにはdataIOの設定jsonが主に保存され、初期値はルートの`cache`フォルダとなります。変更はcuiIOで直ぐに書き換えることが可能です。

# 開発者向け
開発者用情報です。
## クラス内のdataに型定義
`dataIO.data`にアクセスする際、初期値の型は`any`となっていますが、その型を任意の型に置き換えることが出来ます。
```ts
interface hogedataIOextJSON extends dataIO.dataIO {
  json: {
    hoge: string
  }
}
class {
  data: hogedataIOextJSON
  constructor() {
    this.data = new dataIO.dataIO()
  }
  data: hogedataIOextJSON
}
```
このような形で「**XXXX**dataIOextJSON」というフォーマットを利用したinterfaceを作成し、クラスに定義することでjson内のデータの管理が楽になります。