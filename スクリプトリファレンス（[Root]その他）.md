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

***

## <a name="Function-InstanceGet">インスタンスの取得
### 関数（動的）  
````
Script_SpriteStudio6_Root InstanceGet(
        int idParts
    )
````

### 引数  
- idParts : パーツID

### 返値  
インスタンスパーツのアニメーション制御クラス  
null ... インスタンスがない / 失敗（エラー）

### 解説  
指定したパーツの持つインスタンスアニメーションのアニメーション管理クラス（Script_SpriteStudio6_Root）の実体を取得します。  

パーツIDは、[IDGetParts関数](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88%5BRoot%5D%E3%83%91%E3%83%BC%E3%83%84%EF%BC%89#Function-IDGetParts)で取得してください。  
  
本関数が失敗時以外で（正常終了値として）nullを返す場合には、下記があります。
- 指定したパーツがインスタンスパーツでない  
※一応よくある誤指定なのでエラーではないとして記載してありますが……これは明確に指定ミスです。
- 指定したパーツがインスタンスアニメーションの実体を持っていない  
※SpriteStudio6上で存在しないアニメーションをインスタンスとして呼び出していたり・Unity上で何らかの理由でインスタンスアニメーションオブジェクトを消去していたりしないかをチェックしてください。
