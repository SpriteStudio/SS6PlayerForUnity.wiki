SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）のセル・セルマップ管理関係の機能群のスクリプトリファレンスです。

***

## <a name="Function-TableGetCellMap">セルマップテーブルの取得
### 関数（動的）  
````
Library_SpriteStudio6.Data.CellMap[] TableGetCellMap(
        bool flagInUse=true
    )
````

### 引数  
- flagInUse: 現在使用中のセルマップテーブルか？
### 返値  
セルマップテーブルへの参照
null ... 失敗（エラー）

### 解説  
アニメーションに割り当たっているセルマップテーブル（セルマップ情報の配列）を取得します。  
  
flagInUseの設定は下記の仕様です。
- false : アニメーションデータに元々設定してあるセルマップテーブルを取得します。  
[TableSetCellMap関数](#Function-TableSetCellMap)などを使用して変更した使用中のセルマップテーブルではなく、変更前のアニメーションデータに設定されているセルマップテーブルが対象です。
- true : 現在使用中のセルマップマップテーブルを取得します。  
[TableSetCellMap関数](#Function-TableSetCellMap)などを使用して変更した使用中のセルマップテーブルが対象です。
※アニメーションオブジェクトが実体化してから、特段セルマップテーブルを変更していない場合は、trueとfalseでは同じセルマップテーブルへの参照を返します。

***

## <a name="Function-CellChangeParts">パーツの参照セルの変更
### 関数（動的）  
````
bool CellChangeParts(
        int idParts,
        int indexCellMap,
        int indexCell,
        Library_SpriteStudio6.KindIgnoreAttribute ignoreAttribute
    )
````

### 引数  
- idParts : パーツID
- indexCellMap : 変更後のセルが格納されているセルマップ番号
- indexCell : 変更後のセルのセルマップ内番号
- ignoreAttribute : 変更したセルの有効期間  
    - NON : アニメーションデータでセル変更されるまで有効
    - NOW_ANIMATION : 再生アニメーションを変更するまで有効
    - PERMANENT : アニメーションオブジェクト生存期間中有効
### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
動的セル変更機能です。  
再生中のアニメーションで参照しているセルを変更します。  
この機能を使用することで、アニメーションで表示しているセルを差し替えることができます（データ自体に影響を与えません。つまり指定したアニメーションオブジェクトで再生しているセルだけが差し替わります）。  
  
パーツIDは、[IDGetParts関数](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88%5BRoot%5D%E3%83%91%E3%83%BC%E3%83%84%EF%BC%89#Function-IDGetParts)で取得してください。  
  
セルマップ番号は[IndexGetCellMap関数](#Function-IndexGetCellMap)などで取得してください。  
セル番号は、取得したセルマップ番号から[CellMapGet関数](#Function-CellMapGet)で取得したセルマップ情報のIndexGetCell関数などを使用して取得してください。  

ignoreAttributeで指定する変更したセルの有効期間は、アニメーションデータで設定されている「参照セル」のキーデータを「どのように無視するか」と言い換えることができます。
- NON  
再生中のアニメーションで次に参照セルのデータが出現した時に、本関数での設定はアニメーションデータの参照セルで上書きされます。  
※MonoBehaviour.Updateのタイミングで本関数を使用した場合、SS6PUのアニメーションの更新処理はLateUpdateのタイミングで実行されるため、同じフレーム位置で本関数での変更とアニメーションでの更新が起こった場合、アニメーションデータの参照セルが優先されます。
- NOW_ANIMATION  
AnimationPlay関数などで再生しているアニメーションを変更するまで、本関数でのセルの変更設定が適用されます（アニメーションデータでの参照セルのキーデータを無視します）。  
※「アニメーション合成」機能を使用している場合、パーツIDが参照しているアニメーションを再生しているトラックに新しいAnimationPlay関数が適用されるまでの間となります。
- PERMANENT  
AnimationPlay関数などで再生しているアニメーションが変更されても、本関数でのセルの変更設定が適用されます。

また、本関数でセル変更を設定した後で再度本関数を使用した場合に、ignoreAttributeは後で実行された本関数の設定が適用されます（例えば、先にPERMANENTでセル変更を設定した後、いずれかのタイミングでNOW_ANIMATIONでセル変更を設定した場合、NOW_ANIMATIONの有効期間設定に変更されます）。  
  
本関数を「メッシュ」パーツに指定しても、参照しているセルを変更することができます。  
ただし、「メッシュセルに定義されている頂点や分割情報」や「パーツに設定されているウェイトなどの情報」（これらを総じて「メッシュバインド情報」と呼称します）は変更できません。  
つまり、図柄が変わるだけになりますので注意してください（また、メッシュセルの場合、変更前後のセルの大きさが異なっている場合、変更前のセルの大きさが優先されますので、その点にも注意してください）。


