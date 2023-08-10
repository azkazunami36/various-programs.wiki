# Share Dataとは？
Share DataはcuiIOとexpressdの架け橋となり、さらにはマルチタスクのための重要なポイントです。これがないとプログラムは正しく動作せず、秩序が乱れることもあります。
主にこのWikiは開発者に向けての記事なので、通常の利用者は理解をして頂かなくても構いません。
### Share Data の利用方法
Share Dataの型定義はts-library/vpManageClass.tsファイルにあります。以下のように利用します。重複を防止するため、ジェネリクス系統は禁止です。
```typescript
interface shareData {
    [programName: string]: any // ここに様々なオブジェクトやデータ等、functionもok。あくまでも例なので、anyはやめてください。
    discordBot: discordBot.discordRealTimeData // 例としてクラス型を入れる。
    setting: { // 例として設定の一時データを保存することもできる。
        status?: boolean
    }
    hogeProgram: { // テストコードのための型定義
        func: (typeof (Anonymous class))
    }
}
const shareData: shareData = {
    hogeProgram: {
        func: new class {
            set = 0
            constructor() { }
            start() {
                set = 1
            }
            stop() {
                set = 0
            }
        }
    }
}
shareDate.hogeProgram.func.start() // テストコードが浮かばない
```
こうすることにより、cuiIOとexpressdでデータを共有したり、実行中のデータを保存することができます。ですが、突然の終了時にデータが損失するのを免れるために、なるべくdataIOを利用して保存を行なってください。
