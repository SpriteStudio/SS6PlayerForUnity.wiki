インポータの「Batch Import」モードには、下記のオプション群があります。  

![Importer-Batch-Overview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/Batch/Overview.jpg)

- [Output log file](#OutputLogFile)
- [Not break processing when error occurs](#NotBreakError)
- [「Options」オプション](#Group-Options)


### <a name="OutputLogFile">Output log file
チェックされている場合、バッチインポートの結果をテキストログファイルに出力します。  
チェックされていない場合は、ログファイルの出力は行いません。  
  
ログファイルの出力を行う場合、[Importボタン](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC#Button-Import)を押した後に、ログを格納するためのテキストファイルを指定するダイアログが開きます。
  
ログファイルは下記のようなフォーマットになっています。
    `
    SS6PU-Message: [Date imported] 月/日/年 時:分:秒 AM/PM UTCとの時差
    SS6PU-Message: [In charge] PC名 (ユーザー名)
    SS6PU-Message: Importing Start [インポートしたsspjファイルのフルパス]
    SS6PU-Message: Success
    `
インポートの途中で発生した警告やエラーなども出力されます。  


