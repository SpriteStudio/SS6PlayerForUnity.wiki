SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）の様々なタイミングで受け取ることができるコールバック関係の機能群のスクリプトリファレンスです。

***

## <a name="Function-FunctionTimeElapse">時間経過管理関数定義

### プロパティ（動的）  
````
Library_SpriteStudio6.CallBack.FunctionTimeElapse FunctionTimeElapse
````

### 定義関数型
````
float Function(Script_SpriteStudio6_Root scriptRoot)
````

### 定義関数引数  
- scriptRoot : 処理元のアニメーションオブジェクト

### 定義関数返値  
経過時間（1.0fが1秒）

### 解説  
アニメーションオブジェクト毎に「前の処理サイクルから今回の処理サイクルまでにかかった時間」を決定する関数を定義することが可能です。  
nullに設定すると、初期状態に戻し・その場合の経過時間は「UnityEngine.Time.deltaTime」と等価になります。  
  
主な用途として、アプリケーションやアニメーションオブジェクト毎で特殊な経過時間を処理する場合に、このプロパティを使用して定義した関数でアニメーションの持つ全ての再生トラックに対して、経過時間を指定することができます。  
※各再生トラックは、「この定義関数から指定された経過時間に、それぞれのトラックの再生時間係数（アニメーション再生時などに与えたrateTime）を乗算した時間」をトラックの経過時間とします。  
  



***
