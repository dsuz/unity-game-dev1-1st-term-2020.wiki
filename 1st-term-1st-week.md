# 授業の流れの説明

前期でやることについて説明する。

- 2D ゲームを作る
  1. 第１ターム - ブロック崩し
  1. 第２ターム - スクロールシューティングゲーム

# 環境の確認
Unity と Visual Studio がインストールされ、正しくセットアップされているか確認する。確認方法と、問題がある時の対処方法については「[Visual Studio の Unity 用セットアップ](https://www.youtube.com/watch?v=-896MbXkJVU#t=02m41s)」を参照してください。

（※）この授業では Unity 2019.3, Visual Studio 2019 を標準とします

# Standard Asset のパッケージをダウンロードする
[![Standard Asset のパッケージをダウンロードする](http://img.youtube.com/vi/a7PvUT2ORcg/0.jpg "Standard Asset のパッケージをダウンロードする")](https://www.youtube.com/watch?v=a7PvUT2ORcg)
1. Unity Hub を起動し、新しいプロジェクトを作る
    - テンプレートは 2D にすること
    - 誤って 3D にしてしまったとしても後で変更できます

2. [StandardAssets2D.unitypackage](https://github.com/dsuz/unity-game-dev1-1st-term-2020/raw/master/UnityPackages/StandardAssets2D.unitypackage) をダウンロードしてプロジェクトにインポートする
    - このパッケージは "Standard Assets" の一部を抜き出したものです
    - Standard Assets 全体については後で説明します

# 各部分の説明
[![各部分の説明](http://img.youtube.com/vi/a7PvUT2ORcg/0.jpg "各部分の説明")](https://www.youtube.com/watch?v=a7PvUT2ORcg&t=67s)
1. Unity の各ウィンドウの説明
1. 用語の説明
    - アセット
    - シーン
    - オブジェクト (GameObject)

# Standard Assets（一部）を使ってみる

## 2D のゲームを実行する
まずは動くものを実行してみましょう。

[![2D のゲームを実行する](http://img.youtube.com/vi/a7PvUT2ORcg/0.jpg "2D のゲームを実行する")](https://www.youtube.com/watch?v=a7PvUT2ORcg&t=202s)

1. Project ウィンドウの /Assets/Scenes/2dCharacter をダブルクリックして開く
2. Play ボタンをクリックして実行する
    - 操作は以下の通り
      - カーソルキーもしくは AD で左右に動く
      - スペースでジャンプ
      - 左 Ctrl でしゃがむ

## 実際に作ってみる
先ほど動かしたものと同じようなものを作ってみましょう。

[![実際に作ってみる](http://img.youtube.com/vi/YsfBfU9mTIQ/0.jpg "実際に作ってみる")](https://www.youtube.com/watch?v=YsfBfU9mTIQ)

1. 新しいシーンを作り、保存する
2. Project ウィンドウの /Assets/Standard Assets/2D/Prefabs 以下の次のアセットをシーンにドラッグ＆ドロップして適当に配置する
    - CharacterRobotBoy（一つだけ配置する）
    - 以下の足場（複数配置してよい）
      - Platform04x01
      - Platform08x01
      - Platform12x01
      - Platform16x01
      - Platform36x01
    - CratePink（複数配置してよい）
    - PlatformRamp（複数配置してよい）
3. オブジェクトとして設置した後は Move Tool（移動ツール）、Rotate Tool（回転ツール）を使って配置しましょう
4. シーンを実行し、動作を確認する
5. 実行を停止する
6. Main Camera オブジェクトに Camera 2D Follow コンポーネントを追加し、Target に Hierarchy から CharacterRobotBoy オブジェクトをアサイン（※）する
7. シーンを実行し、動作を確認する

（※）アサインとは設定でオブジェクトを割り当てるべきところに割り当てること

# Standard Assets 全体を使ってみる
先ほど使ったものは Standard Assets の一部でしたが、他の部分も見てみましょう。

## Standard Assets をインポートする
[![Standard Assets 全体を使ってみる](http://img.youtube.com/vi/KxMDDMk8lWk/0.jpg "Standard Assets 全体を使ってみる")](https://www.youtube.com/watch?v=KxMDDMk8lWk)

1. [Standard Assets](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-for-unity-2017-3-32351) をダウンロードし、プロジェクトにインポートする
2. 以下の２つのエラーが出ることを確認する
   ```
   Assets\Standard Assets\Utility\ForcedReset.cs(6,27): error CS0619: 'GUITexture' is obsolete: 'GUITexture has been removed. Use UI.Image instead.'
   ```
   ```
   Assets\Standard Assets\Utility\SimpleActivatorMenu.cs(10,16): error CS0619: 'GUIText' is obsolete: 'GUIText has been removed. Use UI.Text instead.'
   ```
3. 上のエラーを修正する [StandardAssetsFix.unitypackage](https://github.com/dsuz/unity-game-dev1-1st-term-2020/raw/master/UnityPackages/StandardAssetsFix.unitypackage) を追加でインポートする
4. Project ウィンドウの /Assets/SampleScenes/Scenes の下に色々なシーンがあるので、開いて実行してみましょう

# エディターウインドウをレイアウトする
各ウインドウを閉じたり、呼び出したり、レイアウトを変えてみよう。
## 参考

- [Unity ウィンドウレイアウトのススメ](https://youtu.be/GhkBnbR1ZYw)
- [ワークスペースのカスタマイズ](https://docs.unity3d.com/ja/2018.1/Manual/CustomizingYourWorkspace.html)

# ブロック崩しの完成品を実行してみる
新しいプロジェクトを作り、[Breakout.unitypackage](https://github.com/dsuz/unity-game-dev1-1st-term-2020/raw/master/UnityPackages/Breakout.unitypackage) をインポートして実行してみましょう。これからしばらくは、これの作り方を学び、改造・改良して自分のゲームを作ることを学んでいきます。

# おさらい

以下の用語は覚えておきましょう。

- 主な (General) ウィンドウ（一部をビューと呼ぶこともある）
  - シーンビュー
  - ヒエラルキーウィンドウ
  - インスペクター
  - プロジェクトウィンドウ
  - コンソールウィンドウ
  - ゲームビュー
- 各ツール
  - Move Tool（移動ツール）
  - Rotate Tool（回転ツール）
  - Scale Tool（拡大・縮小ツール）
- シーン
- アセット
- オブジェクト (GameObject)
- アタッチ
- アサイン

## 参考

1. [主なウィンドウ](https://docs.unity3d.com/ja/current/Manual/UsingTheEditor.html)
1. [その他のウィンドウ](https://docs.unity3d.com/ja/current/Manual/OtherViews.html)

# 学習リソース

- [玉転がし](https://unity3d.com/jp/learn/tutorials/s/roll-ball-tutorial)
- Standard Asset の使い方
    - [Standard Assets - Asset Store](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-32351)
    - [Unity5で新しくなった新StandardAssetsと、Sample Assets（Beta)](http://tsubakit1.hateblo.jp/entry/2015/03/10/042846)
    - [Standard Assetsのサンプルゲームまとめ。アイデア探しに使えます！](https://miyagame.net/standard-assets/)
    - [1日目：UnityのStandard Assetsで遊ぶ～車編～](http://www.rcc.ritsumei.ac.jp/?p=6421)
    - [スタンダードアセットのEnvironmentを使用して水面を作成する手順](https://xr-hub.com/archives/3452)
    - [Unityでアセットのインポートをし、キャラクターを動かすまで](https://gametukurikata.com/operation/assetimport)