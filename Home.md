=========================================================

# SS6Player For Unity v1.1.32 : master

## SS6Player For Unity v2.0 Beta-2 : develop / sampledevelop

Copyright © CRI Middleware Co., Ltd.

=========================================================

## はじめに

本ソフトウェアは OPTPiX SpriteStudio 6 で作成したアニメーションを Unity 上で再生するためのプレイヤープログラムのパッケージです。  
OPTPiX SpriteStudio 6専用です。OPTPiX SpriteStudio 5を使用する場合は[SS5Player For Unity](https://github.com/SpriteStudio/SS5PlayerForUnity/wiki)を使用してください。  

現在、developブランチとsampledevelopブランチで、Ver.2.0 β版をリリースしております。  
※Ver.2.0は、Ver.1.1.xまでにインポートしたデータと互換性がありませんので、ご注意ください（データは再インポートが必要になります）。また、スクリプトなどについても一部互換性がなくなっております。  

- Ver.2.0.xへ更新する際の注意点は[こちらを参照してください](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/81)。（Ver.2.0.x更新履歴） 
- Ver.1.1.xへ更新する際の注意点は[こちらを参照してください](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/53)。（Ver.1.1.x更新履歴）  
- Ver.1.0.xへ更新する際の注意点は[こちらを参照してください](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/13)。（Ver.1.0.x更新履歴）  
- Ver.0.9.xへ更新する際の注意点は[こちらを参照してください](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/6)。（Ver.0.9.0更新履歴）  

## （重要）Ver.2.0 Beta に更新される際の注意点  
Ver.2.0.xはシーケンス機能及びカスタムシェーダ機能への対応の関係から、**Ver.1.1.x系とはデータが異なっております。**  
そのため、Ver.1.1.x系でインポートしたデータも、Ver.2.0.xでは再インポートする必要があります。  
また、各種機能を操作する際のクラス・関数なども一部削除・新規作成・変更されております（プログラム面でも互換性が失われております）。  
ご注意ください。

## （重要）Ver.1.1.9に更新される際の注意点  
Ver.1.1.9から（Unity2018.3で正式実装された）新形式のプレハブ出力に対応しました。  
ただし、ご使用のUnityのバージョンによっての注意点がありますので、必ず[こちら](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/68)をご通読いただき、お手元のプロジェクト等への影響などのご検討後に更新をご判断ください。


## （重要）Ver.1.0.xからVer.1.1.0へ更新される際の注意点  
Ver.1.1.0はデフォーム機能の対応などの関係から、Ver.1.0.x系とはデータが異なっております。
そのため、Ver.1.0.x系でインポートしたデータも、Ver.1.1.0では再インポートする必要があります。[詳細](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/57)

特に開発中や運用中のプロジェクト等で、Ver.1.1.0への更新される際には、ご注意くださいますようお願い申し上げます。


## （重要・更新）Ver.1.0.23以前をご使用の方への注意点  
以前から本項にてアナウンスしておりました通り、SS6Player for Unity Ver.1.1.0のリリースをもちまして、Ver.1.0.23以前の旧シェーダ群を廃止・消去いたしました。
  
特に開発中や運用中のプロジェクト等で、Ver.1.0.23以前から（Ver.1.0.26以降のバージョンを経由しないで直接）Ver.1.1.0への更新される際には、ご注意くださいますようお願い申し上げます。


## プレイヤーの対応バージョンについて  
  
[対応バージョン一覧](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E5%AF%BE%E5%BF%9C%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E4%B8%80%E8%A6%A7)

- SS6PlayerForUnity Ver2.0 Beta 以降 : [バージョン履歴詳細（Ver2.0.x）](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/81)
  - Unity 2019.4 (LTS) 以降
  - SpriteStudio 6.5 / 6.6.2  

- SS6PlayerForUnity Ver1.1.19以降 : [バージョン履歴詳細（Ver1.1.x）](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/53)
  - Unity 2017.3.0 以降
  - SpriteStudio 6.3.0  

- SS6PlayerForUnity Ver1.1.x : [バージョン履歴詳細（Ver1.1.x）](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/53)
  - Unity 2017.3.0 以降
  - SpriteStudio 6.2.0  

- SS6PlayerForUnity Ver1.0.x : [バージョン履歴詳細（Ver1.0.x）](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/13)
  - Unity 2017.1.0 以降（「Nintendo Switch」環境はUnity5.6以降）   
  - SpriteStudio 6.0.0  

- SS6PlayerForUnity Ver0.8.0～0.9.5 : [バージョン履歴詳細（Ver0.8.0～Ver1.0.0）](https://github.com/SpriteStudio/SS6PlayerForUnity/issues/6)
  - Unity 2017.1.0 以降（「Nintendo Switch」環境はUnity5.6以降）   
  - SpriteStudio 6.0.0  

## <a name="StartUp">初めての方
- [Unityにアニメーションを表示する](https://www.webtech.co.jp/help/ja/spritestudio/guide/output6/unity/)
- [複数のsspjをUnity上で連続再生する](https://www.webtech.co.jp/help/ja/spritestudio/guide/output6/unity_continuous_play/) 
- [Unityでキャラクターを動かす方法](https://www.webtech.co.jp/help/ja/spritestudio/guide/output6/unity_chara_action/)

## <a name="Process-To-Import">データのインポート手順
[こちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86)

## <a name="Process-To-Play">アニメーションの再生
[こちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F)

[スクリプトの解説はこちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)

## <a name="sample">サンプルプログラム
[sampledevelopブランチ](https://github.com/SpriteStudio/SS6PlayerForUnity/tree/sampledevelop/Assets/SpriteStudio6Sample)にアニメーション制御のサンプルが含まれていますので参考にしてください。  

## <a name="branch">各ブランチの違い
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

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SS6PlayerForUnity/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SS6PlayerForUnity/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS6PlayerForUnity/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SS6PlayerForUnity/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SS6PlayerForUnity/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `SpriteStudioTechSupport@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:SpriteStudioTechSupport@webtech.co.jp?subject=[SS6PlayerForUnity]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

### 旧バージョンのドキュメントについて
[SpriteStudioArchiveをご参照ください。](https://github.com/SpriteStudioArchive)  

=========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

=========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。