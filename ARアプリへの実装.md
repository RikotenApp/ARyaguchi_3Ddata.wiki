# アニメーションの名前をチェックする

まずは作成したアニメーションの名前を知る必要があるので、作成したdaeファイルをテキストエディタで開いてください。下図の矢印が指しているところがアニメーションの名前となります。

おそらく *unnamed_animation__1* と命名されていると思います。名前をコピーしたらテキストエディタは閉じても構いません。

<img width="937" alt="11" src="https://user-images.githubusercontent.com/51015143/79456128-ece99680-8028-11ea-8823-b7df1d9d1665.png">
<br> 
<br> 
<br> 

# Xcodeにデータを取り込む

gitに用意されている[ARyaguchi_XcodeProject](https://github.com/Rikoten/ARyaguchi_3Ddata/tree/master/ARyaguchi_XcodeProject)を用意し、ARkittest.xcodeprojを開いてください。

そして、art.scnassetsの中に作成したdaeファイルをドラッグ&ドロップしてください。

<img width="1440" alt="12" src="https://user-images.githubusercontent.com/51015143/79456131-ee1ac380-8028-11ea-85da-0423fba90b59.png">
<br> 
<br> 

次に、ViewController.swiftを開き、下図のようにdaeファイルの名前とアニメーションの名前を対応する場所に入力してください。

```swift
//　3Dデータの名前を入力
var ARName: String  = "Yaguchi_Panic"
// アニメーションの名前を入力
var animationName: String  = "unnamed_animation__1"
```

<img width="1440" alt="13" src="https://user-images.githubusercontent.com/51015143/79456111-e4915b80-8028-11ea-98a7-c93229029f6e.png">
<br> 
<br> 
<br> 

# ビルド

コードも完成したので、これでビルドしてみましょう。ARを使うので実機でビルドしてください。

平面を認識したら、画面をタッチするとそこに矢口くんが現れます。これで完成です。お疲れ様でした。
<br> 
<br> 
![14](https://user-images.githubusercontent.com/51015143/79456146-f410a480-8028-11ea-9134-8a4c80cc19fd.PNG)