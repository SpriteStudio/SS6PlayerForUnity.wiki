> [!IMPORTANT]
> 後継の **SpriteStudio Player for Unity** を公開しています。
>
> <https://github.com/cri-middleware/SSPlayerForUnity>
>
> [対応プラットフォーム](https://cri-middleware.github.io/SSPlayerForUnity/ja/setup/install/#対応プラットフォーム)と、[対応環境](https://cri-middleware.github.io/SSPlayerForUnity/ja/setup/install/#対応環境)の Unity のバージョンを確認のうえ、移行してください。
>
> 移行の手順は [SS6Player for Unity からのマイグレーション](https://cri-middleware.github.io/SSPlayerForUnity/ja/migration_from_ss6/) を参照してください。アセットの `.sspj` からの再インポートと、スクリプトの書き換えが必要です。
>
> プラットフォームごとの Player とツールは [SpriteStudio Docs](https://cri-middleware.github.io/SpriteStudio-Docs/ja/) を参照してください。

=========================================================

# SS6Player For Unity v2.2.5 : master

## SS6Player For Unity v2.3.1 : develop

Copyright © CRI Middleware Co., Ltd.

=========================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio で作成したアニメーションを Unity 上で再生するためのプレイヤープログラムのパッケージです。  
OPTPiX SpriteStudio 6, 7用です。OPTPiX SpriteStudio 5を使用する場合は [SS5Player For Unity](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki) を使用してください。  

### （重要）Ver.2.3.0以降に更新される際の注意点  
Ver.2.3.0以降のバージョンは、Ver.2.1.x / Ver.2.2.x系でインポートしたデータは使用できません。**格納されているデータが異なっております。**  
そのため、Ver.2.1.X系及びVer.2.2.x系でインポートしたデータも、Ver.2.3.xでは再インポートする必要があります。  
また、各種機能を操作する際のクラス・関数なども一部削除・新規作成・変更されております（プログラム面でも互換性が失われております）。  
ご注意ください。  

また、Ver.2.3.0は、Ver.2.2.x系の動作仕様を受け継いでおりますので、Ver.2.1.x系の動作と実装の更新ではありません（Unity-Nativeモードをご使用の方はご注意ください）。  
※SS6PモードとUnity-UIモードは、Ver.2.1.x系とVer.2.2.x系の仕様差はありませんが、Unity-Nativeモードに限って細かな挙動の差異と実装の異なりがあります。  

<br>

## プレイヤーの対応バージョンについて  

SS6Player for Unityは、各バージョンによって対応している SpriteStudio 及び Unity のバージョンが異なっています。  
詳細は、[こちら（対応バージョン一覧）](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7)を参照ください。  

<a id="StartUp"></a>

## 初めての方
- [Unityにアニメーションを表示する](https://www.webtech.co.jp/help/ja/spritestudio7/guide/output/unity/)
- [複数のsspjをUnity上で連続再生する](https://www.webtech.co.jp/help/ja/spritestudio7/guide/output/unity_continuous_play/) 
- [Unityでキャラクターを動かす方法](https://www.webtech.co.jp/help/ja/spritestudio7/guide/output/unity_chara_action/)

<br>

<a id="Process-To-Import"></a>

## データのインポート手順
[こちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86)

<br>

<a id="Process-To-Play"></a>

## アニメーションの再生
[こちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F)

[スクリプトの解説はこちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)

<br>

<a id="sample"></a>

## サンプルプログラム
[sampledevelopブランチ](https://github.com/SpriteStudio/SS6PlayerForUnity/tree/sampledevelop/Assets/SpriteStudio6/Sample)にアニメーション制御のサンプルが含まれていますので参考にしてください。 

※Ver.2.0以前は（Unityプロジェクト内の）「SpriteStudio6Sample」というアセットフォルダにサンプルが格納されていましたが、Ver.2.1以降は「SpriteStudio6/Sample」の下に移動しております。ご注意ください。  

<br>

<a id="branch"></a>

## 各ブランチの違い
SS6PUは現在3つのブランチを持っています。

- [masterブランチ](https://github.com/SpriteStudio/SS6PlayerForUnity/tree/master/)  
    現在の安定版のバージョンで、原則UnityのAssetStoreで提供されているバージョンと同じものになります（本Wikiの先頭に書かれているバージョンも、原則このバージョンです）。
- [developブランチ](https://github.com/SpriteStudio/SS6PlayerForUnity/tree/develop/)  
    現在の最新バージョンで、SS6PU本体のみのものです。  
    原則masterブランチよりも新しく、機能追加やバグ修正が先行して行われているバージョンになります。  
    ただし、状況によってmasterブランチのものよりも安定性に欠ける場合があります。
- [sampledevelopブランチ](https://github.com/SpriteStudio/SS6PlayerForUnity/tree/sampledevelop/)  
    サンプルコードを集めたブランチです（SS6PU本体はdevelopブランチと同じバージョンが反映されていますので、違いはサンプルの有無となります）。

状況に応じて、必要とするブランチを使い分けていただくことが可能です。

<br>

## ご注意・プレイヤーの制限
[こちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%81%94%E6%B3%A8%E6%84%8F)

### 使用可能なアトリビュートについて  
SpriteStudio6上で、SS6Player for Unityで使用可能なアトリビュートだけ表示するには、  
- 本リポジトリの「/plugins/」フォルダ内の「player_settings」フォルダを（フォルダごと）
- 「マイドキュメント/SpriteStudio/plugins/」にコピー

してください。  
※「マイドキュメント/SpriteStudio」の下にサブディレクトリが存在していない場合、サブディレクトリを作成してください。  
  
プロジェクト設定の互換性設定に以下の項目が増え、アトリビュートを制限する事が出来ます。  
※SpriteStudio6起動中だった場合、ファイルのコピー後に設定ウィンドウにある「更新」ボタンを押してください。
- 「SS6PlayerForUnity」  
「SS6PU」モードでインポートする際の使用可能アトリビュート設定です。
- 「SS6PlayerForUnity(Unity-Native)」  
「Convert To Unity-Native」モードでインポートする際の使用可能アトリビュート設定です。
 
使用できるアトリビュートの詳細は互換性一覧を確認してください。  
[OPTPiX SpriteStudio 互換性の比較表 SS6P for Unity、
Unity-Native](
https://docs.google.com/spreadsheets/d/1mdBaMO6QUVNh6cpvN7WeA5BDknqBgtwkl2QUUFTEuEE/)  
使用できないアトリビュートについてはインポート時に警告を出して無視されます。  

<br>

<a id="inquiry"></a>

## お問い合わせ

ご質問、ご要望、不具合のご報告は [Issues](../issues) に投稿してください。  
非公開でのお問い合わせを希望される場合は、[ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。  

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

=========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

=========================================================

* SpriteStudio, Web Technologyは、株式会社ＣＲＩ・ミドルウェアの登録商標です。
* その他の商品名は各社の登録商標または商標です。