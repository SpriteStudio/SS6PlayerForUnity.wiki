（現在このページは編集中です。そのため内容の正確性などについては保証しません。本ページの解説としての参照は、もうしばらくお待ちください）。

SS6Player For Unity（以降「SS6PU」）の[「SpriteStudio6 Player（SS6Player）」モード](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC)でインポートしたデータを（Unityの）Timeline上で制御することができます。  
本機能は、SS6PU Ver.2.1.0以降で有効です（Ver.2.1.0未満ではサポートされておりません）。  

<br>

---

## <a name="Menu">機能解説メニュー

- [基本仕様](#Timeline-Basic)
- [Timelineへの配置方法](#Timeline-SetTimeline)
- [Timelineで制御するオブジェクトに複雑な動作をさせる場合](#Timeline-Complex)
- [Playableトラックへの対応](#Timeline-TrackPlayable)
- [コールバック機能](#Timeline-Callback)

<br>

---

## <a name="Timeline-Basic">基本仕様
SS6Playerモードでインポートした下記のプレハブ（のシーン上の実体＝オブジェクト）は、（Unityの）Timeline上で制御することが可能です。  
- 「アニメーション」オブジェクト（「Script_SpriteStudio6_Root」コンポーネント）
- 「エフェクト」オブジェクト（「Script_SpriteStudio6_RootEffect」コンポーネント）
- 「シーケンス」オブジェクト（「Script_SpriteStudio6_Sequence」コンポーネント）
- 「複製描画」オブジェクト（「Script_SpriteStudio6_Replicate」コンポーネント）

いずれのオブジェクトも以下の共通仕様での対応となっています。  
1. 「UnityEngine.Timeline.ITimeControl」クラスの継承クラスです。  
    つまりそのままTimeline上に配置した場合「Controlトラック」に登録される形になります。  
    Playableトラックへの対応などの指針などについては、[こちらを参照してください](#Timeline-TrackPlayable)。  

2. いずれのオブジェクトも（それぞれのコンポーネントで）「タイムライン中で動作している間、オブジェクトからコールバックを行う」機能がついているため、（都度Playableトラック対応に拡張しなくても）動作中のオブジェクト自身への簡単な制御を行うことなどが可能です。

<br>

---

## <a name="Timeline-SetTimeline">Timelineへの配置方法
シーンを制御するTimelineを作成して、シーン上に配置したSS6PUのアニメーションをTimeline上に設定する簡単な手順を解説します。  

基本的に、UnityのTimeline機能そのものの仕様や扱い方などについては、[UnityのTimelineの解説](https://docs.unity3d.com/ja/2018.4/Manual/TimelineSection.html)などをご参照ください。  
※リンク先のバージョンが「Unity2018.4」になっていますが、これは（Timelineの解説目的で）現時点において「Unity2019LTS以前のバージョンで」「日本語訳の記載が多い」バージョンにしてあるだけです。ですので、ご希望のUnityのバージョンが特定されている場合、リンク先でそのUnityのバージョンに変更していただけますようお願いいたします。  

<br>

### <a name="Timeline-SetTimeline-CreateAsset">Timelineのアセットとインスタンスを作成

1. Timelineアセットを作成  
    Projectウィンドウで、Timelineアセットを作成するアセットフォルダを選択して、右クリックから[Create]-[Timeline]を選択します。  
    ここでは説明用として、
    - Timelineアセットを格納するためのアセットフォルダを「Data_Timeline」
    - 新規作成するTimelineアセット名を「Timeline_Sample」
    
    としておきます。  
    
    これで「Timelineアセット」が作成されました。  

2. Timelineインスタンスを作成（Timelineアセットをシーンに設置）  
    ![Timeline_Play_Step02](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Timeline/Timeline_Play_Step02.jpg)
    
    1で作成したTimelineアセットを、Hierarchyウィンドウ（シーン上）にドラッグ＆ドロップします。
    これで「Timelineインスタンス」がシーン上に作成されました。  

3. Timelineウィンドウを開く  
    Unityの上部メニュー[Window]-[Sequencing]-[Timeline]を選択し、Timelineウィンドウを開きます。  

<br>

### <a name="Timeline-SetTimeline-SetAnmationScene">シーンに操作対象のアニメーションを設置

4. シーン上にTimelineで制御するアニメーションを設置  
    ![Timeline_Play_Step04](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Timeline/Timeline_Play_Step04.jpg)
    
    Timelineで制御するアニメーションのプレハブをProjectウィンドウからHierarchyウィンドウ（シーン）にドラッグ＆ドロップします。  
    制御したいアニメーションがすでにシーン上に存在している場合には、本作業はいりません。  

    ここでは、SS6PUの「[アニメーション](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E7%94%A8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%9A%E3%82%AF%E3%82%BF%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC)」を設置していますが、「[エフェクト](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A8%E3%83%95%E3%82%A7%E3%82%AF%E3%83%88%E7%94%A8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%9A%E3%82%AF%E3%82%BF%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC)」「[シーケンス](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%B7%E3%83%BC%E3%82%B1%E3%83%B3%E3%82%B9%E7%94%A8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%9A%E3%82%AF%E3%82%BF%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC)」「[複製描画](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E8%A4%87%E8%A3%BD%E6%8F%8F%E7%94%BB%E7%94%A8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%9A%E3%82%AF%E3%82%BF%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC)」の各オブジェクトについても（初期設置と初期再生内容の設定方法が異なるだけで）ほぼ同じ操作となります。  

5. Timelineウィンドウにシーン上のアニメーションを設定  
    ![Timeline_Play_Step05](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Timeline/Timeline_Play_Step05.jpg)
    
    Hierarchyウィンドウ上で、シーンに設置してあるTimelineインスタンスを選択するとTimelineウィンドウにTimelineインスタンスの内容が出力されます（新規作成状態の場合は中身は空です）。  
    その上で、4で設置したシーン上のアニメーションをTimelineウィンドウにドラッグ＆ドロップします。  
    
    正常にTimeline上にアニメーションが加わった場合、「Control Track」のクリップとして追加されています（既存のControl Trackなどにドロップすると、そのトラック内の別クリップとして設置されます）。  
    
    この後で、（Timeline上のクリップの）インスペクタやTimelineウィンドウ上で、このクリップの「位置」「長さ」などをご希望の形に調整してください。  

この状態で、Unity上でシーンを実行すると、Timeline上でクリップの区間内でアニメーションが動作・表示されているかと思います。  
これで、1つのアニメーションをTimeline上に設置して再生する作業の完了です。  

<br>

---

## <a name="Timeline-Complex">Timelineで制御するオブジェクトに複雑な動作をさせる場合

Timelineに設置したSS6Playerモードのオブジェクトに対して、もっと複雑な動作などを行わせる場合には下記の手段などで実現できます。  

1. Timelineの「Animation Track」などを併用して座標などの動きを与える。
2.  該当するアニメーションを制御するクラス（C#スクリプト）を作成して、「Playable Track」として動作させる（「Playable Track」として扱うための拡張を行う場合の概要は[こちらを参照してください](#Timeline-TrackPlayable)）。
3. 該当するアニメーションオブジェクトか、シーン上の他のGameObjectにC#スクリプトを付けて、アニメーションオブジェクトの各コンポーネントクラス（Script_SpriteStudio6_Root・RootEffect・Sequence・Replicate）にコールバックを設置して、そのコールバックを受けて制御を行う（コールバック機能の概要は[こちらを参照してください](#Timeline-Callback)）。

※上記1と2については、Timeline上で3Dモデルなどを操作する場合とほぼ近似の方法です。  

<br>

---

## <a name="Timeline-TrackPlayable">Playableトラックへの対応
Playableトラックなどへの対応については、アプリケーション仕様や都合などにその運用や実装が大きく右されるため、現状はアプリケーション側で別途独自に対応を行う必要があります。  
※後に、それらをサートするヘルパーのクラス・関数ライブラリなどを実装する可能性はあります。  

<br>

---

## <a name="Timeline-Callback">コールバック機能




<br>

