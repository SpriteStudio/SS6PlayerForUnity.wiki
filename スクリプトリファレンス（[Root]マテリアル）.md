SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）のマテリアル管理関係の機能群のスクリプトリファレンスです。

***

## <a name="Function-MaterialGet">マテリアルの取得
### 関数（動的）  
````
UnityEngine.Material MaterialGet(
        int indexCellMap,
        Library_SpriteStudio6.KindOperationBlend operationBlend,
        Library_SpriteStudio6.KindMasking masking
    )
````

### 引数  
- indexCellMap : セルマップ番号
- operationBlend : ブレンド種別
- masking : マスキング種別
### 返値  
対象マテリアルの参照  
null ... マテリアルが未割当 / 失敗（エラー）

### 解説  
現在アニメーションが使用しているマテリアルテーブルから（描画に使用している）マテリアルを取得します。  
原則、アニメーション制御のTableMaterial変数から直接取得することは避けてください。  
※SS5PUまではTableMaterialから直接取得するのが仕様でしたが、SS6PUからは直接取得は極力行わないで下さい（配列添字の処理などが面倒なこともあり、非推奨・消極的禁止とします）。  
  
indexCellMapは対象とするセルマップで、0オリジンの番号（インデックス）です。  
  
operationBlendは対象とするブレンド種別で、下記の指定となります。
- MASK_PRE : マスク描画前描画用
- MASK : マスク描画用
- MIX : 描画モード「ミックス」用
- ADD : 描画モード「加算」用
- SUB : 描画モード「減算」用
- MUL : 描画モード「α乗算」用
- MUL_NA : 描画モード「乗算」用
- SCR : 描画モード「スクリーン」用
- EXC : 描画モード「除外」用
- INV : 描画モード「反転」用
  
maskingは対象とするマスキング種別で、下記の指定となります。
- THROUGH : マスク対象非チェック（マスキングなし）用
- MASK : マスク対象チェック（マスキングあり）用
