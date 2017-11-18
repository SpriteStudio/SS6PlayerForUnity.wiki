SS6Player for Unity（以降「SS6PU」）のアニメーション制御用クラス（Script_SpriteStudio6_Root）の再生トラック管理関係の機能群のスクリプトリファレンスです。

***

## <a name="Function-CountGetTrack">再生トラック数の取得
### 関数（動的）  
````
int CountGetTrack()
````

### 引数  

### 返値  
トラック数  
-1 ... 失敗（エラー）

### 解説  
現在の再生トラック数を取得します。  
アニメーションの再生管理は再生トラックで行われるため、再生トラック数は同時に再生管理できるアニメーションの最大数とほぼ同義になります。  

***

## <a name="Function-TrackReboot">再生トラック数の変更

### 関数（動的）  
````
bool TrackReboot(int count)
````

### 引数  
- count : トラック数

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
現在の再生トラック数を変更します。  
  
countに0以下の値を与えないでください（明確なトラック数指定が必要です）。  
もし、現在のトラック数とcountが同じなら、本関数は何も変更しません。  
  
また、変更前の再生管理情報なども持ち越されますが、トラック数が増減した場合は下記の動作特性があります。 
- トラックが増えた場合  
増えた分のトラックは停止状態になっており、増えたトラックに割り当たっているパーツは存在しません。
- トラックが減った場合  
減った分のトラックの情報は消失し（再生していたアニメーションの情報も消失します）、消失したトラックに割り当たっていたパーツは「どのトラックにも割り当たっていない状態（実質何のアニメーションも反映しない）」になります。 
ただし、消失したトラックに割り当たっていたパーツをそのまま未割当のままにすることは、アニメーションの最終結果が不安定になりがちですので、推奨しません（なるだけ速やかに再割当を行ってください）。  
  
また、トラックが増減する時は必ず「トラック及びそれに関連する情報群のワークエリアを再取得する」ため、（そのような運用の価値性は乏しいですが）頻繁にトラック数の増減を行うことは推奨しません。  
原則、「初期設置時などに必要十分なトラック数を確保する」ことを推奨します。  

***

## <a name="Function-TrackConnectParts">再生トラックをパーツに接続

### 関数（動的）  
````
bool TrackConnectParts(
        int idParts,
        int indexTrack,
        bool flagChildParts = false
    )
````

### 引数  
- idParts : パーツID
- indexTrack : トラック番号
- flagChildParts : 子パーツの扱い

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
指定パーツに、指定トラックの再生アニメーションを反映するように設定します。  
この機能を使用することで、ひとつのアニメーションオブジェクトに対して、複数のアニメーションを合成して反映することができます。  
  
idPartに「-1」を設定すると、全てのパーツに対してindexTrackを設定します（「idPart=0・flagChildParts=true」と同じ動作を行います）。  
パーツIDは、[IDGetParts関数](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88%5BRoot%5D%E3%83%91%E3%83%BC%E3%83%84%EF%BC%89#Function-IDGetParts)で取得してください。  
  
flagChildPartsは、「true時はidPartsの子パーツにもindexTrackを設定」「false時はidPartsのみにindexTrackを設定」の動作となります。  

***


## <a name="Function-TrackTransition">トラックトランジション開始

### 関数（動的）  
````
bool TrackTransition(
        int indexTrack,
        int indexTrackSlave,
        float time,
        bool flagCancelPauseAfterTransition
    )
````

### 引数  
- indexTrack : トラック番号（マスタ）
- indexTrackSlave: トラック番号（スレーブ）
- time: 遷移時間
- flagCancelPauseAfterTransition: 遷移後の一時停止状態の扱い

### 返値  
true ... 成功  
false ... 失敗（エラー）

### 解説  
トラックトランジション（アニメーションのクロスフェード）を開始します。  
  
indexTrack（マスタトラック）のアニメーションに対して、indexTrackSlave（スレーブトラック）のアニメーションを、時間経過に比例してブレンドしながら移行します。  
移行はtime秒で終了し、移行後はindexTrackSlaveでの再生状況はそのままindexTrackに移行し・indexTrackSlaveは未再生状態になります（その時点で、直前までのindexTrackの再生状況は廃棄されます）。  
  
indexTrackは移行前の（元）アニメーションで、indexTrackSlaveは移行後のアニメーションを再生するトラック番号です。  
双方のトラックは、本関数の実行前（寸前で構いません）までに[AnimationPlay関数](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88%5BRoot%5D%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%EF%BC%89#Function-AnimationPlay)でそれぞれのアニメーションが再生されている必要があります。  
マスタとスレーブ双方とも再生していても・一時停止していても構いませんが、最低でもスレーブトラックでアニメーションが再生状態（未再生でなく・かつ[AnimationStop状態](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%88%5BRoot%5D%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%EF%BC%89#Function-AnimationStop)でない）にある必要があります。  
※つまり、双方のトラックとも再生状態であれば「アニメーションが動きながらブレンド」しますし、双方のトラックとも一時停止していれば「マスタの一時停止したフレームからスレーブの先頭フレームへの補間」という動きになります（無論、どちらかが再生状態でどちらかが一時停止状態でも、相応のブレンドを行います）。  
  
timeの単位は秒で、1.0で1秒を表します。  
トランジションは「必ずtimeで終了」し、その最中にマスタまたはスレーブのアニメーション再生が終了状態になっても、必ず遷移にはtime秒の時間を要します（その期間、アニメーションも遷移も終了したことにはなりません。つまり、後述の遷移終了のコールバックは、本関数からtime後に起こることになります）。  
マスタとスレーブで再生されているアニメーションのブレンド率は、「本関数実行からの経過時間 / time」の値（0.0～1.0）になります。  
  
flagCancelPauseAfterTransitionは、大半の場合スレーブ側が一時停止状態にあった場合に有効な指定で「trueの場合、遷移が終了した段階で、トラックの一時停止状態を解除」「falseの場合、トラックの一時停止状態を保持」します（つまりスレーブが一時停止していない状態では、どちらの設定でも挙動が変わらないことになります）。  
  
遷移終了のタイミングは、マスタトラックのFunctionPlayEndTrackに登録されている関数でコールバックを受けることができます（トラック再生終了コールバック受領関数と同じになりますが、遷移終了の場合スレーブトラック情報なども渡されますので、明確にどちらかの判別がつきます）。  
