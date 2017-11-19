SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）のパーツ管理関係の機能群のスクリプトリファレンスです。

***

## <a name="Function-CountGetParts">アニメーション番号の取得
### 関数（動的）  
````
int CountGetParts()
````

### 引数  

### 返値  
パーツ数  
-1 ... 失敗（エラー）

### 解説  
アニメーションで使用されているパーツ数を取得します。  

***

## <a name="Function-IDGetParts">パーツIDの取得

### 関数（動的）  
````
int IDGetParts(string name)
````

### 引数  
- name : パーツ名

### 返値  
パーツID  
-1 ... 失敗（エラー）

### 解説  
アニメーションで使用されているパーツを示すIDを取得します。  
アニメーションを制御する際でパーツを扱う場合、必ずこの値が必要になります。  
  
アニメーションのオブジェクト（シーン上の実体に限らず、その元になっているプレハブなど）が同一である限り、パーツ名とIDは静的に一対になっています（元のデータが再インポートなどで変わらない限り、名前に対応したパーツIDが変わることはありません）。  
そのため、使用する頻度が高いパーツの場合、目的のパーツIDをキャッシュ（最初に取得して、その値を保持）しておくことを推奨します。  
  
パーツIDは、「0 ～ CountGetParts-1」の値をとります。  


***

## <a name="Function-RootGetHighest">最親Rootの取得

### 関数（静的）  
````
Script_SpriteStudio6_Root RootGetHighest()
````

### 引数  

### 返値  
指定されたアニメーション制御を制御している最親のScript_SpriteStudio6_Root  
null ... エラー / 自身が最親

### 解説  
自身を起点として、自身が他のアニメーションオブジェクトの子（インスタンスアニメーション）であった場合、制御している最上位のアニメーションオブジェクトを取得します。

***

## <a name="Function-Parts-RootGet">アニメーション制御クラスの取得

### 関数（静的）  
````
Script_SpriteStudio6_Root RootGet(
        GameObject gameObject,
        bool flagApplySelf=true
    )
````

### 引数  
- gameObject : 起点となるGameObject
- flagApplySelf : gameObject自身を検査に含むか

### 返値  
最初に発見されたScript_SpriteStudio6_Rootの参照  
null ... 失敗（エラー） / 発見できなかった

### 解説  
gameObjectを起点とし子のGameObjectを走査して、最初に発見されたアニメーション制御（Script_SpriteStudio6_Root）を返します。  
  
注意点としては、「最初に発見された」という点です。  
gameObjectの直下（直子）にあるGameObject群までは「最初に発見された＝最も浅い階層にある」ということが保証されますが、孫以上の階層になった場合、「最初に発見された＝最も浅い階層にある」ということが保証されなくなります。  
  
flagApplySelfをfalseにすると、gameObject自身は走査対象に含まず、直子のGameObject群から走査を開始します。

