## まずはダウンロード

自作した3DモデルをARアプリで表示させてみたい。でもXcodeやったことない。

そんな方でもできるようにサンプルコードを用意しておきました。

まずは [App Store](https://apps.apple.com/jp/app/xcode/id497799835?mt=12) からXcodeをダウンロードしてください。

ダウンロードできたらXcodeにさくっとApple IDの登録を済ませてしまいましょう。



## ARアプリのビルド

とりあえずこのgitをクローンして[ARyaguchi_MakingKit](https://github.com/Rikoten/ARyaguchi_3Ddata/tree/master/ARyaguchi_MakingKit)の中のARkittest.xcodeprojを開いてください。

起動したら左のメニューの一番上のARkittestを選択し、下図の赤い四角のところに登録したApple IDを選択してください。

<img width="1440" alt="1" src="https://user-images.githubusercontent.com/51015143/79470881-e402c000-803c-11ea-92bd-3c7115c64e0f.png">
<br>
<br> 
その後、パソコンにスマホを接続したら、左上のGeneric iOS Deviceを選択し、一番上の自分のスマホを選択してください。
<br>
<br> 
<img width="491" alt="2" src="https://user-images.githubusercontent.com/51015143/79470884-e533ed00-803c-11ea-908b-cdacce3c6954.png">

この状態で左上の ▶︎ を押せば実機にアプリを入れることができます。

しかし、入ったアプリを実行しようとしても「このディベロッパーは信用されていません」といったエラーが出ると思います。この場合、スマホの設定から一般を開くと、登録したApple IDが表示されている青文字の項目が見つかります。その項目からディベロッパーの信頼を設定しましょう。

ここまでできればXcodeの知識については問題ありません。AR矢口くんの作り方に進みましょう。

