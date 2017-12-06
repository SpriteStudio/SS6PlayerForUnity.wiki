インポータの「SpriteStudio6 Player」モードには、下記のオプション群があります。  

![Importer-SS6PU-Overview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Overview.jpg)

- [「Basic」オプション](#Group-Basic)
- [「PreCalculation」オプション](#Group-PreCalculation)
- [「Collider」オプション](#Group-Collider)
- [「Overwrite Confirm」オプション](#Group-OverwriteConfirm)
- [「Checking SSxx Version」オプション](#Group-CheckingSSxxVersion)
- [ 高度(Advanced)なオプション](#Group-Advanced)

上記の中で、注意していただきたいのが「高度(Advanced)なオプション」の中にあるオプション群です。  
基本的に「高度(Advanced)なオプション」の中にあるオプション群は、通常の状態でSS6Player for Unity（以降「SS6PU」）を使用している分には設定を変更する必要のないオプション群です。  
むしろ、SS6PUの詳細な仕様を十分に理解していない状態で操作すると誤動作を招きかねないオプション群となります。  
これらの値を変更する時には、十分な注意を払うようにしてください。

## <a name="Group-Basic">「Basic」オプション
このグループには、基本的なインポート状態を設定するためのオプションがまとめられています。

![Importer-SS6PU-Basic](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Basic.jpg)

### <a name="Group-Basic-CreateControlPrefab">Create Control-Prefab
チェックされている場合、「制御プレハブ」を作成します。  
[「制御プレハブ」（の目的と役割）についてはこちらを参照してください。](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F#ControlPrefab)

### <a name="Group-Basic-CreateProjectFolder">Create Project Folder
チェックされている場合、指定されたインポート先のアセットフォルダの直下にインポートしたsspjファイルのボディ名のアセットフォルダを作成して、その下に全てのデータを（各サブフォルダを作成して）格納します。  
チェックされていない場合は、指定されたインポート先のアセットフォルダの下に全てのデータを（各サブフォルダを作成して）格納します。

### <a name="Group-Basic-InvisiblePartsToHide">"Invisible" part to "Hide" attribute
チェックされている場合、SpriteStudio6上でパーツが不可視（フレームコントロールのパーツ名の前の目のアイコンが閉じている）場合、そのパーツは「全てのフレームが非表示」としてインポートします（パーツが削除されるわけではありません）。  
チェックされていない場合、SpriteStudio6上でのパーツの可視状態に関わらず、非表示のキーデータに従ってアニメーションをインポートします。

### <a name="Group-Basic-TrackingAssets">Tracking Assets
チェックされている場合、最初にインポートした後に、データ群の一部（例えばテクスチャのみ）を別のアセットフォルダなどに移動したりした場合でも、再インポート時にアニメーション用プレハブとエフェクト用プレハブの内容を見て、データの移動先を追跡して上書インポートを行います。  
チェックされていない場合、データの移動先の追跡を行わず、指定したアセットフォルダの下に（最初のインストールと同じように）データを作成します。  
  
注意点としては、アニメーション用プレハブとエフェクト用プレハブ（初期状態では「PrefabAnimation」「PrefabEffect」の中のプレハブ群）については、最初のインポート時と同じサブフォルダとファイル名でないと、追跡を行いません（この2種類のプレハブが、追跡の起点となるためです）。  
また、制御用プレハブを作成する指定であった場合は、制御用プレハブも同様になります。  
  
削除されていたデータ等があった場合、最初のインポートと同じサブフォルダ名とファイル名で新規にデータが作成されます。

## <a name="Group-PreCalculation">「PreCalculation」オプション
このグループには、インポート時に事前計算やデータの加工を行うことでプレーヤーの動作などを軽くするためのオプションがまとめられています。  

![Importer-SS6PU-PreCalculation](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/PreCalculation.jpg)

### <a name="Group-PreCalculation-FixSprite">Fix Sprite
**※本オプションはVer0.9.0で廃止になりました。**  
実装した結果、SS6PUではほとんど（SS5PUの「Calculate In Advance」オプションほど）恩恵を受けることができないことが判明したため、通常の処理を簡素にして（更に）高速化していくとともに・別の事前計算オプションを思索するほうが有益だと判断いたしました。  
本オプションの実装を待たれていた方々におかれましては申し訳ありませんが、何卒ご理解の程お願い申し上げます。

### <a name="Group-PreCalculation-TrimTransparentPixels">Trim transparent-pixels
チェックされていた場合、セルのデータを事前に検査して、透明ピクセルを部分をなるだけ含まないセルの大きさに変更することで、GPUのフィルレートを稼ぎます。  
ただし、チェック時には以下のようなデメリットが生じますので、目的にあわせて運用を判断してください。  
- パーツカラーや動的パーツカラー（AdditionalColor）の効果状態が変わる可能性があります。
- 動的セル変更・動的セルマップ変更の機能を使用した場合に結果が変わる場合があります。
- マテリアル書き換えによるテクスチャ変更の機能が（ほとんどの場合）期待通りの結果になりません。

## <a name="Group-Collider">「Collider」オプション
このグループには、「当たり判定」データをインポートする時の設定を行うためのオプションがまとめられています。  
「当たり判定」を使用する際の注意点については、[こちらを参照してください](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%81%94%E6%B3%A8%E6%84%8F#Caution-Usable-Collider)。  

![Importer-SS6PU-Collider](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Collider.jpg)

### <a name="Group-Collider-AttachCollider">Attach Collider
チェックされていた場合、SpriteStudio6上でパーツにあたり判定を設定していた場合に、パーツに対応するGameObjectにコライダが付加されます。  
チェックされていない場合、SpriteStudio6上でのパーツの当たり判定設定に関わらず、GameObjectにコライダがつきません。

### <a name="Group-Collider-AttachRigidBody">Attach Rigid-Body
チェックされていた場合、コライダにRigid-Bodyを設定します。  
Rigid-Bodyが設定されているか否かでUnityの衝突判定の特性やSS6PUのアニメーションデータに指定する衝突時のコールバックの種類が変わるので、目的と実装にあわせて指定してください。

### <a name="Group-Collider-SizeZ">Collider Size-Z
パーツが描画面に正対している（X軸回転やY軸回転していない）時のコライダのZ軸方向の厚みです。  
あたり判定が円形である場合、コライダはカプセルになり、その円柱部の長さになります。  
あたり判定が四角形である場合、コライダはボックスになり、直方体の厚みになります。

## <a name="Group-OverwriteConfirm">「Overwrite Confirm」オプション
このグループには、データを更新インストールする際にデータの上書きの確認を行うかどうかのオプションがまとめられています。

![Importer-SS6PU-OverwriteConfirm](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/OverwriteConfirm.jpg)

### <a name="Group-OverwriteConfirm-PrefabAnimation">Prefab-Animation
チェックされていると、アニメーション用プレハブを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-PrefabEffect">Prefab-Effect
チェックされていると、エフェクト用プレハブを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-DataCellMap">Data-CellMap
チェックされていると、セルマップの静的データを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-DataAnimation">Data-Animation
チェックされていると、アニメーションの静的データを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-DataEffect">Data-Effect
チェックされていると、エフェクトの静的データを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-MaterialsForAnimation">Materials for Animation
チェックされていると、アニメーション用のマテリアルを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-MaterialsForEffect">Materials for Effect
チェックされていると、エフェクト用のマテリアルを上書しようとした場合に確認ダイアログが出ます。

### <a name="Group-OverwriteConfirm-Textures">Textures
チェックされていると、テクスチャを上書しようとした場合に確認ダイアログが出ます。


## <a name="Group-CheckingSSxxVersion">「Checking SSxx Version」オプション
このグループには、データのバージョンチェックを行って対応していないデータの無効バージョンのチェックなどを行うかどうかのオプションがまとめられています。  
  
チェックされている場合は、「SpriteStudio6のデータであるに関わらず、対応バージョンではない」データである場合に警告を出します（主にアプリケーション開発時でのデータミスのチェッカになると思います）。  
  
チェックされていない場合は、原則的に「対応しているデータより古いバージョンを検知した場合は、対応している最も古いバージョンとして」「対応しているデータより新しいバージョンを検知した場合は、対応している最も新しいバージョンとして」扱います。  
  
※ただし、このオプションの設定をもってSpriteStudio5のデータを読むことはできません（SpriteStudio5のデータは互換性の関係で「読むことができません」ので、必ずSpriteStudio6で保存しなおしてからインポートしてください）。  
※本オプションは、（現状では対応していないSpriteStudio6のデータはないため）将来的な予備のために搭載されていますので、現在は本オプション群は未チェック状態で構いません。

![Importer-SS6PU-CheckingVersion](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/CheckingSSxxVersion.jpg)

### <a name="Group-CheckingVersion-SSPJ">SSPJ(Project)
チェックされていると、SpriteStudio6のプロジェクト（sspj）の無効バージョンチェックを行います。

### <a name="Group-CheckingVersion-SSCE">SSCE(CellMap)
チェックされていると、SpriteStudio6のセルマップ（ssce）の無効バージョンチェックを行います。

### <a name="Group-CheckingVersion-SSAE">SSAE(Animation)
チェックされていると、SpriteStudio6のアニメーション（ssae）の無効バージョンチェックを行います。

### <a name="Group-CheckingVersion-SSEE">SSEE(Effect)
チェックされていると、SpriteStudio6のエフェクト（ssee）の無効バージョンチェックを行います。


## <a name="Group-Advanced"> 高度(Advanced)なオプション
基本的に本オプション群はみだりに変更しないでください。  
また、変更する際でもSS6PUの詳細な仕様を十分に理解してから行うようにしてください（設定を間違えると誤動作などを起こす可能性があるオプション群です）。  

![Importer-SS6PU-AdvancedOverview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_Overview.jpg)

- [「Naming Assets」オプション](#Group-Advanced-NamingAssets)
- [「Naming Asset-Folders」オプション](#Group-Advanced-NamingAssetFolders)
- [「Attribute data Packing」オプション](#Group-Advanced-AttributePacking)


### <a name="Group-Advanced-NamingAssets">「Naming Assets」オプション
各データのアセット名を付ける際に、データ種別やsspj名を接頭語として付与するためのオプション群です。  
主に、アセットバンドルなどにデータを格納する際に名前が重複しないようにするためのものですが、初期設定の段階で基本的には重複しないように設定されています（「Add SSPJ-Name」以外は、原則として変更する必要のないオプションです）。  
通常の使用方法では回避できないアセットバンドルへの格納状態などを制御する際に使用してください。  
  
指定によってどのようなアセット名になるかは、「State of Assets-Naming」のフォールドアウト（折りたたみ）を開くと表示されます。  
  
現在設定されているモード以外のモードの設定は操作できません。

![Importer-SS6PU-AdvancedNamingAssets](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_NamingAssets.jpg)

#### <a name="Group-Advanced-NamingAssets-AddSSPJName">Add SSPJ-Name
インポートしたSpriteStudio6のプロジェクト（sspj）のファイル名を追加します。

#### <a name="Group-Advanced-NamingAssets-Texture">Texture
テクスチャに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-PrefabAnimation">Prefab-Animation
アニメーション用プレハブに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-PrefabEffect">Prefab-Effect
エフェクト用プレハブに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-DataCellMap">Data-CellMap
セルマップの静的データに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-DataAnimation">Data-Animation
アニメーションの静的データに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-DataEffect">Data-Effect
エフェクトの静的データに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-MaterialAnimation">Material-Animation
アニメーション用マテリアルに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-MaterialEffect">Material-Effect
エフェクト用マテリアルに付ける接頭句を指定します（空欄にすると何も付与しません）。


### <a name="Group-Advanced-NamingAssetFolders">「Naming Asset-Folders」オプション
各データ別の格納サブフォルダ名を変更することができるオプション群です。  
本グループも[「Naming Assets」オプション](#Group-Advanced-NamingAssets)と同様に、特殊な格納状態が必要になった時以外は変更する必要のないオプションです。  

![Importer-SS6PU-AdvancedNamingAssetFOlders](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_NamingAssetFolders.jpg)

#### <a name="Group-Advanced-NamingAssetFolders-Texture">Texture
テクスチャを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-PrefabAnimation">Prefab-Animation
アニメーション用プレハブを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-PrefabEffect">Prefab-Effect
エフェクト用プレハブを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-DataCellMap">Data-CellMap
セルマップの静的データを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-DataAnimation">Data-Animation
アニメーションの静的データを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-DataEffect">Data-Effect
エフェクトの静的データを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-MaterialAnimation">Material-Animation
アニメーション用マテリアルを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-MaterialEffect">Material-Effect
エフェクト用マテリアルを格納するサブフォルダ名を指定します。


### <a name="Group-Advanced-AttributePacking">「Attribute data Packing」オプション
アニメーションの各アトリビュートデータの格納形式を変更するためのオプション群です。  
このオプションは、変更に際して相当なSS6PUの仕様への理解が必要になります。  
各アトリビュートに対して使用不可能なデータ形式は選択できないようになっていますが、これらのデータ格納形式はデータの大きさやパフォーマンスに直結しますので、特段の理由とSS6PUへの理解がない限り操作しないでください。  
[各格納形式の特性はこちらを参照ください。](#Group-Advanced-AttributePackingKind)

![Importer-SS6PU-AdvancedAttributePacking](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_AttributeDataPacking.jpg)

#### <a name="Group-Advanced-AttributePacking-Status">[Common]Status
非表示・左右上下反転・イメージ反転や描画チェイン情報の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-Position">[Common]Position
X/Y/Z座標の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-Rotation">[Common]Rotation
X/Y/Z軸回転の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-Scaling">[Common]Scaling
X/Yスケールの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-ScalingLocal">[Common]ScalingLocal
X/Yローカルスケールの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-RateOpacity">[Common]RateOpacity
不透明度の格納形式を選択します。  
このアトリビュートは、ローカル不透明度とマスク強度と格納領域を共有します。  
  
※本項目に「CPE & Interpolate（変化点抽出+補間式）」を指定した場合、「不透明度」を格納する際には「Stadard CPE（変化点抽出）」が適用されます（「ローカル不透明度」「マスク強度」は設定通りになります）。  
[理由の詳細はこちらの解説を参照してください](#Group-Advanced-AttributePackingKind)。

#### <a name="Group-Advanced-AttributePacking-PartsColor">[Common]PartsColor
パーツカラーの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PositionAnchor">[Common]PositionAnchor
X/Yアンカー座標の格納形式を選択します。  
※設定項目は存在しますが、SS6PUはアンカーには非対応なので設定しても意味はありません（将来での対応もしくは拡張用に予約してあります）。

#### <a name="Group-Advanced-AttributePacking-RadiusCollision">[Common]RadiusCollision
当たり半径の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-UserData">[Common]UserData
ユーザーデータの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-Instance">[Common]Instance
インスタンスの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-Effect">[Common]Effect
エフェクトの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainCell">[Plain]Cell
（Fix Spriteがチェックされていない時の）参照セルの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainSizeForce">[Plain]SizeForce
（Fix Spriteがチェックされていない時の）X/Yサイズの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainVertexCorrection">[Plain]VertexCorrection
（Fix Spriteがチェックされていない時の）頂点変形の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainOffsetPivot">[Plain]OffsetPivot
（Fix Spriteがチェックされていない時の）原点オフセットの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainPositionTexture">[Plain]PositionTexture
（Fix Spriteがチェックされていない時の）UV X/Y移動の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainScalingTexture">[Plain]ScalingTexture
（Fix Spriteがチェックされていない時の）UV X/Yスケールの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-PlainRotationTexture">[Plain]RotationTexture
（Fix Spriteがチェックされていない時の）UV回転の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-FixIndexCellMap">[Fix]IndexCellMap
（Fix Spriteがチェックされている時の）参照セルのセルマップ番号の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-FixCoordinate">[Fix]Coordinate
（Fix Spriteがチェックされている時の）頂点座標の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-FixUV0">[Fix]UV0
（Fix Spriteがチェックされている時の）UV情報の格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-FixSizeCollision">[Fix]SizeCollision
（Fix Spriteがチェックされている時の）長方形コリジョンのサイズの格納形式を選択します。

#### <a name="Group-Advanced-AttributePacking-FixPivotCollision">[Fix]PivotCollision
（Fix Spriteがチェックされている時の）長方形コリジョンの原点情報の格納形式を選択します。

## <a name="Group-Advanced-AttributePackingKind">アトリビュートの格納形式の特性について
まず、これらの格納形式で注意すべき点としては、各形式が「全てのアトリビュートに対応しているわけではない」という点です。  
さらにそれぞれ目的や特性が異なりますので、それらを理解した上で使い分けない限り、望んだパフォーマンス（速度・メモリ双方）が出ない場合が少なくないという点にも注意してください。

### 「Stadard Uncompressed」（非圧縮）
完全非圧縮のデータで、全フレーム分のデータが展開された形で保持されます。  
この形式は実装してはいますが、実際に指定することは現実的ではありません（そのため、現時点では設定間違いを抑えるために、設定できないようにしてあります）。  
また、展開するとかえって扱いが難しくなるアトリビュートを扱うことはできません。  
  
基本的にこの形式でのデータを作成することで、「アトリビュート毎の省略時の値の違い」「継承の解決」などを行っています（つまり、各形式の格納をするための「格納前の生（RAW）データ」を作成する「最基底」のデータ構造としての存在意義が一番大きい形式です）。  

- 非対応アトリビュート
    - ユーザーデータ
    - インスタンス（再生設定）
    - エフェクト（再生設定）

### 「Stadard CPE」（変化点抽出）
現状、唯一「全てのアトリビュート」に対応した格納形式で、この形式が「SS6PUの基礎データ格納形式」かつ「バランスが取れている」形式といえると思います。  
キーデータ間の補間を全て展開した上で、「値が変化している」箇所を抽出して格納しています。  
ただ、常に補間が発生しているようなデータに対しては、データサイズが非圧縮に漸近するというデメリットを持っています。  
  
- 非対応アトリビュート
    - （なし）

### 「CPE & Flyweight」（変化点抽出 + GOF's Flyweight pattern）
※この形式は、Ver.0.8.0では実装されていません。Ver.1.0.0までに実装予定です。  
  
Standard CPEでのデータの増加を抑えるために「GOF's Flyweight pattern」を併用して、同じデータ値の重複格納を抑制した格納形式です（「各アニメーション中の各アトリビュート毎で持っている変化点での値辞書を、複数のアニメーションとアトリビュート間での共通辞書に変えた」と言い換えることができます）。  
主に、同じデータ要素が出現することが多いデータをターゲットにした特性を持っています。  
  
- 非対応アトリビュート
    - ステータス（非表示などチェック状態のみのアトリビュートの集合）
    - 参照セル
    - ユーザーデータ
    - インスタンス（再生設定）
    - エフェクト（再生設定）

### 「CPE & Interpolate」（変化点抽出 + 補間式）
※この形式は、Ver.0.8.0では実装されていません。Ver.1.0.0までに実装予定です。  
  
Standard CPEでのデータの増加を抑えるために、「直線」「加速」「減速」のCPU負荷が低い補間式を用いている箇所は補間式のまま格納して、その他のリアルタイムで求めるには重い補間式については展開した後にCPEを適用する方式です。  
※「直線」「加速」「減速」補間のみを用いている場合、SpriteStudio6上のキーフレームのデータのみが格納される方式となります。  
  
ただし、「補間をすることができないアトリビュート」「継承できるアトリビュート」には使用できません。  
そのため、主にローカル不透明度や座標・スケール（下記「※注釈」参照）などに用いることでデータ容量を抑える目的を持っています。  
※「補間をすることができないアトリビュート」は、例えば「参照セル」「ユーザーデータ」などで、本形式で保存する意味がなく・デメリットのみが残るためです。  
※「継承できるアトリビュート」は、例えば「不透明度」などで、（「継承」によって）式では処理できない値の変化になるためです（これが「ローカル不透明度」「マスク強度」は可能でも、「不透明度」が本形式で格納できない理由です）。  

デメリットとしては、タプル（ベクトルなどの複数の値をまとめて持っているもの）は各要素をばらばらに格納しておき、ランタイムでそれぞれ別々に計算してから最終的な値に合成する必要があるため、CPU負荷がStandard CPEに比べて高くなる側面があります。  
  
- 非対応アトリビュート
    - ステータス（非表示などチェック状態のみのアトリビュートの集合）
    - 参照セル
    - 不透明度（強制的にStandard CPEを使用）
    - ユーザーデータ
    - インスタンス（再生設定）
    - エフェクト（再生設定）

※注釈:  
「親子のパーツ間で値の影響がある」ために差が少しわかり辛いですが、ここでの「継承」は  
「X/Y/Z座標・X/Y/Z軸回転・X/Yスケール以外で、親の影響を子が受けるもの」  
を指します。  
X/Y/Z座標・X/Y/Z軸回転・X/Yスケールは「座標変換での親が子に及ぼす値の伝播」であり、「（SpriteStudio6上でいう）継承」と異なることをご理解お願いします。  
「継承できるアトリビュート」の具体例としては「不透明度」「左右反転」「非表示」などが挙げられます。
