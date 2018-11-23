SS6Player for Unity（以降「SS6PU」）のライブラリ部（Library_SpriteStudio6）内の動的パーツカラー制御機能群のスクリプトリファレンスです。

***

## <a name="Function-Lib-AdditionalColor-SetOverall">合成色の設定（均一色指定型）
### 関数（動的）  
````
void SetOverall(
        Library_SpriteStudio6.KindOperationBlend operationBlend,
        Color32 color
    )
````

### 引数  
- operationBlend : 指定合成方法
- color : 指定色

### 返値  

### 解説  
動的カラーパラメータに単一色を設定します。  
  
operationBlendには下記を設定可能です。  
- NON : なし  
動的パーツカラーの使用を一時的に停止して、アニメーションデータに従います。
- MIX : ミックス
- ADD : 加算
- SUB : 減算
- MUL : 乗算

※「MASK_PRE」「MASK」「MUL_NA」「SCR」「EXC」「INV」は設定できません（エラーになります）。

colorにLibrary_SpriteStudio6.Color.AdditionalColor.ColorClear[operationBlend]を与えると、動的パーツカラーを一切かけない（何も影響させない・アニメーションデータも無視する）状態にすることができます。
