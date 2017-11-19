SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）の専属の部位を持たない機能群のスクリプトリファレンスです。

***

## <a name="Function-StatustGetValid">初期化完了状態を取得
### 関数（動的）  
````
bool StatustGetValid()
````

### 引数  

### 返値  
true ... 初期化正常終了
false ... 初期化未了 / 初期化異常終了

### 解説  
アニメーションオブジェクトが「Start」関数の処理を正常に終了しているかを取得します。  
  
同種のプロパティに「StatusIsValid」がありますが、このプロパティは使用しないでください（内部処理用なので、仕様が予告なく変更されることがあります）。

