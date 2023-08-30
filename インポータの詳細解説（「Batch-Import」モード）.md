インポータの「Batch Import」モードには、下記のオプション群があります。  

[本モードで使用する「バッチリスト」のリファレンスはこちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%80%8C%E3%83%90%E3%83%83%E3%83%81%E3%83%AA%E3%82%B9%E3%83%88%E3%80%8D%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9)

![Importer-Batch-Overview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/Batch/Overview.jpg)

- [Output log file](#Group-Basic-OutputLogFile)
- [Not break processing when error occurs](#Group-Basic-NotBreakError)
- [「Options」オプション](#Group-Options)

<a id="Group-Basic"></a>

## 基本オプション
「Batch Import」モードの基本オプションは、（フォールドアウトでたたむことはできず）常に表示されています。  
このグループのオプションはバッチインポート全体の動作指定を設定するためのものです。  

<a id="Group-Basic-OutputLogFile"></a>

### Output log file
チェックされている場合、バッチインポートの結果をテキストログファイルに出力します。  
チェックされていない場合は、ログファイルの出力は行いません。  
  
ログファイルの出力を行う場合、[Importボタン](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC#Button-Import)を押した後に、ログを格納するためのテキストファイルを指定するダイアログが開きます。
  
ログファイルは下記のようなフォーマットになっています。
```
SS6PU-Message: [Date imported] 月/日/年 時:分:秒 AM/PM UTCとの時差
SS6PU-Message: [In charge] PC名 (ユーザー名)
SS6PU-Message: Importing Start [インポートしたsspjファイルのフルパス]
SS6PU-Message: Success
SS6PU-Message: Importing Start [インポートしたsspjファイルのフルパス]
SS6PU-Message: Success
...
```
インポートの途中で発生した警告やエラーなども出力されます。  


<a id="Group-Basic-NotBreakError"></a>

### Not break processing when error occurs
チェックされている場合、バッチインポートの途中でエラーが発生してもバッチインポートを終了しません。  
チェックされていない場合は、エラーが発生した場合はバッチインポートの途中で終了します。  
  
エラーで停止した場合、バッチリスト上のエラーを起こしたファイルが記載されている時点で終了しますので、その行以降のインポート処理は行われていません。

<br>

<a id="Group-Options"></a>

## 「Options」オプション
このグループには、バッチリストを解釈する際の挙動を設定するオプションがまとめられています。  

![Importer-Batch-Oprions](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/Batch/Options.jpg)

<a id="Group-Options-OverwriteConfirm"></a>

### Enable "OverWrite Confirm" settings
チェックされている場合、バッチリスト中の「SettingFile」コマンドで読み込まれたインポート設定内の「Overwrite Confirm（上書き確認）」の設定を有効にします。  
チェックされていない場合は、「Overwrite Confirm」の設定は無視されます。  
  
※通常、バッチインポートを行う場合、都度上書き確認が入るとバッチインポートの意味が非常に薄れることになります。ですので、実用上バッチリストのデバグ時などに使用することが多いと思われます。

<a id="Group-Options-CheckSSxxVersion"></a>

### Enable "Checking SSxx Version" settings
チェックされている場合、バッチリスト中の「SettingFile」コマンドで読み込まれたインポート設定内の「Checking SSxx Version（バージョンチェック）」の設定を有効にします。  
チェックされていない場合は、「Checking SSxx Version」の設定は無視されます。  
  
※実際上、「Checking SSxx Version」の設定自体がデータミスをチェックする色合いが強いため、バッチリストに含まれているsspjファイルを一斉にチェックする時に使用するのが良いと思われます（常時このオプションをチェックしていると、データミスがある場合にログファイルが警告だらけになり、本当に重要な警告を見過ごす場合もあり得るためです）。
