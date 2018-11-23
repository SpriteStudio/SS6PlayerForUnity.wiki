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
原則、アニメーション制御（Script_SpriteStudio6_Rootクラス）の実体が持つTableMaterial変数から直接取得することは避けてください。  
※SS5PUまではTableMaterialから直接取得するのが仕様でしたが、SS6PUからは直接取得は極力行わないで下さい（配列添字の処理などが面倒なこともあり、非推奨・消極的禁止とします）。マテリアルテーブル全体を取得する場合でも[TableGetMaterial関数](#Function-TableGetMaterial)を使用してください。  
  
indexCellMapは対象とするセルマップで、0オリジンの番号（インデックス）です。  
  
operationBlendは対象とするブレンド種別で、下記の指定となります。
- MASK_PRE : マスク描画前描画用
- MASK : マスク描画用
- MIX : 描画モード「ミックス」用
- ADD : 描画モード「加算」用
- SUB : 描画モード「減算」用
- MUL : 描画モード「α乗算」用（半透明考慮）
- MUL_NA : 描画モード「乗算」用（半透明無視）
- SCR : 描画モード「スクリーン」用
- EXC : 描画モード「除外」用
- INV : 描画モード「反転」用

※「α乗算」と「乗算」のラベル名のアプローチ方向が逆になっている（α乗算...Multiple/乗算...Multiple-NonAlpha）ので混乱しないよう注意してください（SS5PUのMULがSpriteStudio6のα乗算の挙動であったために、プレーヤーバージョン間での使用感互換の面からこの命名になっております）。  
  
maskingは対象とするマスキング種別で、下記の指定となります。
- THROUGH : マスク対象非チェック（マスキングなし）用
- MASK : マスク対象チェック（マスキングあり）用

***

## <a name="Function-TableGetMaterial">マテリアルテーブルの取得
### 関数（動的）  
````
UnityEngine.Material[] TableGetMaterial(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse : 現在使用中のマテリアルテーブルか？

### 返値  
マテリアルテーブルの参照  
null ... マテリアルテーブルが未割当 / 失敗（エラー）

### 解説  
アニメーションに割り当たっているマテリアルテーブル（マテリアルの配列）を取得します。  
原則、アニメーション制御（Script_SpriteStudio6_Rootクラス）の実体が持つTableMaterial変数から直接取得することは避けて、本関数を使用してください。  
※SS5PUまではTableMaterialから直接取得するのが仕様でしたが、SS6PUからは直接取得は極力行わないで下さい（配列添字の処理などが面倒なこともあり、非推奨・消極的禁止とします）。  
  
flagInUseの設定は[TableGetCellMap関数](#Function-TableGetCellMap)のflagInUseと同じ仕様です。  
※ただし、対象がセルマップテーブルではなくマテリアルテーブルです。  
  
本テーブルからマテリアルを取得する場合の配列添字は[Material.IndexGetTable関数](#Function-Material-IndexGetTable)を使用するようにしてください。  
※添字を直接単純な式で算出することは不可能ではないですが、後に仕様変更があった場合なども含め、直接算出に有益性がないため、極力そういった処理は避けるようにしてください。

***

## <a name="Function-TableSetMaterial">マテリアルテーブルの設定
### 関数（動的）  
````
bool TableSetMaterial(
        UnityEngine.Material[] tableMaterial
    )
````

### 引数  
- tableMaterial : 設定するマテリアルテーブル

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
アニメーションに使用するマテリアルテーブル（マテリアルの配列）を設定します。  
アニメーション制御（Script_SpriteStudio6_Rootクラス）の実体が持つTableMaterial変数に直接設定しないでください。
※SS5PUまではTableMaterialに直接設定するのが仕様でしたが、SS6PUからは行わないで下さい（SS6PUが誤動作する場合があります）。  
  
アニメーションの元データのマテリアルテーブル（[TableGetMaterial関数](#Function-TableGetMaterial)にfalseを与えた時に取得できるマテリアルテーブル）を変更することはできません。  
あくまで「現在、描画に使用しているマテリアルテーブル」のみ設定可能です。  
  
また、本関数でインスタンスアニメーションなどの子アニメーションのマテリアルテーブルを変更することは、極力避けて・下記関数群を使用してください（本関数を使用した場合、用法によっては正常動作しない場合があります）。  
- インスタンス用 : [TableMaterialChangeInstance関数](#Function-TableMaterialChangeInstance)
- エフェクト用 : [TableMaterialChangeEffect関数](#Function-TableMaterialChangeEffect)

与えられるマテリアルテーブルは、下記の条件（最低限互換である保障）が必要になります。  
- 変更前（正常動作するマテリアルテーブル）のマテリアルテーブル以上の長さが必要です（通常の差替用途では同じ長さになるはずです）。
- アニメーションデータで使用しているセルマップ数分のマテリアルを最低限格納している必要があります。
- 変更前のマテリアルテーブルの対応セルマップ（テクスチャ）と同じ並びである必要があります。
- 配列を設定する際に、合成方法の並びがSS6PUの仕様に即している必要があります。
  
※最後の2つについては、原則、配列添字を[Material.IndexGetTable関数](#Function-Material-IndexGetTable)を使用していれば問題は起こりづらいはずです。

***

## <a name="Function-CountGetTableMaterial">マテリアルテーブルのマテリアル数の取得
### 関数（動的）  
````
int CountGetTableMaterial(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse : 現在使用中のマテリアルテーブルか？

### 返値  
マテリアルテーブルのマテリアル数（配列長）  
-1 ... 失敗（エラー）

### 解説  
アニメーションに割り当たっているマテリアルテーブル（マテリアルの配列）の配列長を取得します。  
主に、現在のマテリアルテーブルと互換のマテリアルテーブルを自力で作成したりする際の、マテリアルテーブルの配列長を取得する場合に使用します。  
  
flagInUseの設定は[TableGetCellMap関数](#Function-TableGetCellMap)のflagInUseと同じ仕様です。  
※ただし、対象がセルマップテーブルではなくマテリアルテーブルです。  
  
本関数で取得したマテリアルテーブルにマテリアルを設定する場合、原則、配列添字を[Material.IndexGetTable関数](#Function-Material-IndexGetTable)を使用するようにしてください。

***

## <a name="Function-TableCopyMaterialShallow">マテリアルテーブルの複製（簡易）
### 関数（動的）  
````
UnityEngine.Material[] TableCopyMaterialDeep(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse : 現在使用中のマテリアルテーブルか？

### 返値  
複製されたマテリアルテーブルの参照  
null ... 失敗（エラー）

### 解説  
アニメーションに割り当たっているマテリアルテーブル（マテリアルの配列）のシャローコピーを取得します。  
マテリアルテーブル自体は別の実体になりますが、そこに設定されている各マテリアルは元のマテリアルテーブルと同じ実体を参照しています。  
  
flagInUseの設定は[TableGetCellMap関数](#Function-TableGetCellMap)のflagInUseと同じ仕様です。  
※ただし、対象がセルマップテーブルではなくマテリアルテーブルです。  

***

## <a name="Function-TableCopyMaterialDeep">マテリアルテーブルの複製（完全）
### 関数（動的）  
````
UnityEngine.Material[] TableCopyMaterialDeep(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse : 現在使用中のマテリアルテーブルか？

### 返値  
複製されたマテリアルテーブルの参照  
null ... 失敗（エラー）

### 解説  
アニメーションに割り当たっているマテリアルテーブル（マテリアルの配列）のディープコピーを取得します。  
マテリアルテーブルも設定されている各マテリアルも別の実体になりますが、マテリアルが参照しているテクスチャ群とシェーダの実体だけは元のマテリアルが参照しているものと同じ実体を参照しています。  
  
それ以外については、[TableCopyMaterialShallow関数](#Function-TableCopyMaterialShallow)と同じです。  

***

## <a name="Function-CountGetTextureTableMaterial">マテリアルテーブルのテクスチャ数の取得
### 関数（動的）  
````
int CountGetTextureTableMaterial(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse : 現在使用中のマテリアルテーブルか？

### 返値  
マテリアルテーブルに含まれているテクスチャ数  
-1 ... 失敗（エラー）

### 解説  
アニメーションに割り当たっているマテリアルテーブルに含まれているテクスチャ数（セルマップ数）を取得します。  
  
flagInUseの設定は[TableGetCellMap関数](#Function-TableGetCellMap)のflagInUseと同じ仕様です。  
※ただし、対象がセルマップテーブルではなくマテリアルテーブルです。  
  
本関数を使用する際に、注意がひとつあります。  
インポートしたSpriteStudio6のデータで1つのテクスチャを複数のセルマップで共有していた場合、インポータはそれを解釈して「テクスチャを共有しているマテリアル」の場合には同じマテリアルを割り当てますが、本関数はその「テクスチャの共有」を考慮しません。  
例えば、SpriteStudio6のデータ上で「セルマップが5ファイル存在しているが・固有のテクスチャは4ファイルしかない（つまり5つのssceの内1つのssceはどれかとテクスチャを共有している）」場合に、本関数が返す値は「5」になります。  
※ですので、本関数は厳密には「セルマップ数を返す」関数です（後に関数名を変更する可能性がありますが、その場合でも移行期間を設けて本関数名を変更するようにするつもりです）。  
  
マテリアルテーブル長から直接算出も可能ですが、後に仕様変更の可能性もあるため、できるだけ直接算出は避けるようにしてください。  

***

## <a name="Function-TableSetMaterialInstance">インスタンスへのマテリアルテーブルの設定
### 関数（動的）  
````
bool TableSetMaterialInstance(
        int idParts,
        UnityEngine.Material[] tableMaterial,
        bool flagInvolveChildInstance=true
    )
````

### 引数  
- idParts : パーツID
- tableMaterial : 設定するマテリアルテーブル
- flagInvolveChildInstance : 子のインスタンスにも適用するか？

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定インスタンスパーツが制御しているインスタンスが現在使用しているマテリアルテーブルを変更します。  
[TableSetMaterial関数](#Function-TableSetMaterial)のインスタンス専用関数です。  
  
tableMaterialはインスタンスが使用しているマテリアルテーブルの最低限互換である必要があります。  
最低限互換という条件については、TableSetMaterial関数の解説を参照してください。  
  
flagInvolveChildInstanceはインスタンスの持つ子アニメーションにもマテリアルテーブルの変更を適用するかを指定します。  
- true : インスタンスの持つ（エフェクトを除く）子アニメーション群にも適用します。
- false : インスタンスのみで子アニメーションには適用しません。

***

## <a name="Function-TableSetMaterialEffect">エフェクトへのマテリアルテーブルの設定
### 関数（動的）  
````
bool TableSetMaterialEffect(
        int idParts,
        UnityEngine.Material[] tableMaterial
    )
````

### 引数  
- idParts : パーツID
- tableMaterial : 設定するマテリアルテーブル

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定エフェクトパーツが制御しているエフェクトが現在使用しているマテリアルテーブルを変更します。  
※マテリアルテーブルの構成が、アニメーションとエフェクトとでは異なるので、注意してください。
  
tableMaterialはエフェクトが使用しているマテリアルテーブルの最低限互換である必要があります。  

***

## <a name="Function-Material-CountGetTable">指定セルマップを格納するためのマテリアルテーブル長の取得
### 関数（静的）  
````
Class: Material
int CountGetTable(
        int countCellMap
    )
````

### 引数  
- countCellMap : セルマップ数

### 返値  
マテリアルテーブルの配列長  
-1 ... 失敗（エラー）

### 解説  
指定セルマップ数を格納するためのマテリアルテーブル長を取得します。  
  
自力でマテリアルテーブルを作成する時のマテリアルテーブル長などに利用してください。  

***

## <a name="Function-Material-IndexGetTable">マテリアルテーブル内インデックスの取得
### 関数（静的）  
````
Class: Material
int IndexGetTable(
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
対象マテリアルのマテリアルテーブル上の配列添字  
-1 ... 失敗（エラー）

### 解説  
指定セルマップ数を格納するためのマテリアルテーブル長を取得します。  
  
自力でマテリアルテーブルを作成する時のマテリアルテーブルの配列添字を扱う時などに利用してください。  
  
（取得するのが添字かマテリアルの違いはありますが）indexCellMap・operationBlend・maskingの仕様は[MaterialGet関数](#Function-MaterialGet)と同じです。

***

## <a name="Function-Material-CountGetTexture">マテリアルテーブルのテクスチャス数の取得
### 関数（静的）  
````
Class: Material
int CountGetTexture(
        UnityEngine.Material[] tableMaterial
    )
````

### 引数  
- tableMaterial : マテリアルテーブル

### 返値  
マテリアルテーブルに含まれているテクスチャ数  
-1 ... 失敗（エラー）

### 解説  
指定されたマテリアルテーブルに含むことができるテクスチャ数（セルマップ数）を取得します。  
  
本関数を使用する際に、注意がひとつあります。  
本関数が返すのは、マテリアルテーブルに含むことができる「セルマップ数」であり厳密には「テクスチャ数」ではありません。  
大半の場合、このセルマップ数とテクスチャ数は同義ですが、複数のセルマップ間でテクスチャを共有しようとした場合に、セルマップ数とテクスチャ数は異なってくることに注意してください。  


***

## <a name="Function-Material-TextureSet">マテリアルテーブルにテクスチャを設定
### 関数（静的）  
````
Class: Material
bool TextureSet(
        UnityEngine.Material[] tableMaterial,
        int indexCellMap,
        Texture2D texture,
        bool flagMaterialNew
    )
````

### 引数  
- tableMaterial : マテリアルテーブル
- indexCellMap : セルマップ番号
- texture : テクスチャ
- flagMaterialNew : マテリアルを新規作成するか？

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
マテリアルテーブルの指定されたセルマップ用にあるマテリアル群に指定されたテクスチャを割り当てます（各セルマップ用には各合成方法別のシェーダが割り当たったマテリアルが存在していますが、その全合成方法用のマテリアル全てに同じテクスチャを設定します）。  
  
flagMaterialNewの指定は下記の仕様です。
- true : （適合した合成種別用のシェーダを設定した）マテリアルを新規で作成して指定テクスチャを設定します。
- false : 現在設定されているマテリアルのテクスチャを指定テクスチャに変更します。
