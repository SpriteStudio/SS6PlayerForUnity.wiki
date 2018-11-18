SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）のセル・セルマップ管理関係の機能群のスクリプトリファレンスです。

***

## <a name="Function-CountGetParts">アニメーション番号の取得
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
- idParts : 
- indexCellMap : 
- indexCell : 
- ignoreAttribute : 

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
アニメーションで使用されているパーツ数を取得します。  

***

