# AR矢口くんとは？
AR矢口くんとは、ARを用いて矢口くんを出現させる、理工展アプリに実装されている機能です。

このwikiでは、矢口くんの新しい動きを作る方法や、出力方法、アプリに導入し実際にARとして表示させる方法を解説していきます。
<br>
<br>
# どうやって作る？
[Blender](https://www.blender.org/)という3D加工ソフトでモデルとアニメーションを作成し、[Xcode](https://apps.apple.com/jp/app/xcode/id497799835?mt=12)というiOSアプリを作成するアプリケーションでARとして表示させるアプリを作成しています。
<br>
<br>
# ファイルの解説
* #### [ARyaguchi_MakingKit](https://github.com/Rikoten/ARyaguchi_3Ddata/tree/master/ARyaguchi_MakingKit)  :  AR矢口くん作成スターターキット
  * パーツごとに分かれた3Dデータ
  * ボーンを適用した3Dデータ
  * サンプルアニメーションを適用した3Dデータ
  * サンプルアニメーションをdaeファイルとして出力したデータ
  * AR矢口くんのベースとなるカラーjpg
* #### [ARyaguchi_AppData.scnassets](https://github.com/Rikoten/ARyaguchi_3Ddata/tree/master/ARyaguchi_AppData.scnassets)   :  現在iOSアプリに使われている3Dデータ
  * 矢口くんのdaeファイル4つ
  * カラーテクスチャ
* #### [ARyaguchi_XcodeProject](https://github.com/Rikoten/ARyaguchi_3Ddata/tree/master/ARyaguchi_XcodeProject)  :  ARお試し用 iOSアプリ
  * Xcodeで作成されたARお試し用iOSアプリ
<br>

# 環境
Xcode Version 11.4 (11E146)

Blender 2.81
<br>
<br>