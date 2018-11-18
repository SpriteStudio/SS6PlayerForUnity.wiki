SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）のセル・セルマップ管理関係の機能群のスクリプトリファレンスです。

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
- indexCellMap : 変更後のセルが格納されているセルマップのインデックス
- indexCell : 変更後のセルのセルマップ内インデックス
- ignoreAttribute : 変更したセルの有効期間  
    - NON : アニメーションデータでセル変更されるまで有効
    - NOW_ANIMATION : 再生するアニメーションを変更するまで有効
    - PERMANENT : アニメーションオブジェクト生存期間中有効
### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
動的セル変更機能です。  
再生中のアニメーションで参照しているセルを変更します。  
この機能を使用することで、アニメーションで表示しているセルを差し替えることができます（データ自体に影響を与えません。つまり指定したアニメーションオブジェクトで再生しているセルだけが差し替わります）。  
  
パーツIDは、[IDGetParts関数](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88%5BRoot%5D%E3%83%91%E3%83%BC%E3%83%84%EF%BC%89#Function-IDGetParts)で取得してください。  
  



***

