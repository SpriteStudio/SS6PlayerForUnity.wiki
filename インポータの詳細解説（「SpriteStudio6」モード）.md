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
### <a name="Group-Basic-CreateProjectFolder">Create Project Folder
### <a name="Group-Basic-InvisiblePartsToHide">"Invisible" part to "Hide" attribute
### <a name="Group-Basic-TrackingAssets">"Tracking Assets

## <a name="Group-PreCalculation">「PreCalculation」オプション
このグループには、インポート時に事前計算やデータの加工を行うことでプレーヤーの動作などを軽くするためのオプションがまとめられています。  
※このグループは、Ver.0.8.0では対応していません。Ver.1.0.0までに実装される予定ですので、少々お待ちください。

![Importer-SS6PU-PreCalculation](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/PreCalculation.jpg)

### <a name="Group-PreCalculation-FixSprite">Fix Sprite
### <a name="Group-PreCalculation-TrimTransparentPixels">Trim transparent-pixels

## <a name="Group-Collider">「Collider」オプション
このグループには、「あたり判定」データをインポートする時の設定を行うためのオプションがまとめられています。

![Importer-SS6PU-Collider](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Collider.jpg)

### <a name="Group-Collider-AttachCollider">Attach Collider
### <a name="Group-Collider-AttachRigidBody">Attach Rigid-Body
### <a name="Group-Collider-SizeZ">Collider Size-Z

## <a name="Group-OverwriteConfirm">「Overwrite Confirm」オプション
このグループには、データを更新インストールする際にデータの上書きの確認を行うかどうかのオプションがまとめられています。

![Importer-SS6PU-OverwriteConfirm](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/OverwriteConfirm.jpg)

### <a name="Group-OverwriteConfirm-PrefabAnimation">Prefab-Animation
### <a name="Group-OverwriteConfirm-PrefabEffect">Prefab-Effect
### <a name="Group-OverwriteConfirm-DataCellMap">Data-CellMap
### <a name="Group-OverwriteConfirm-DataAnimation">Data-Animation
### <a name="Group-OverwriteConfirm-DataEffect">Data-Effect
### <a name="Group-OverwriteConfirm-MaterialsForAnimation">Materials for Animation
### <a name="Group-OverwriteConfirm-MaterialsForEffect">Materials for Effect
### <a name="Group-OverwriteConfirm-Textures">Textures


## <a name="Group-CheckingSSxxVersion">「Checking SSxx Version」オプション
このグループには、データのバージョンチェックを行って対応していないデータバージョンのチェックなどを行うかどうかのオプションがまとめられています。  
※本オプションは、将来的な予備のために搭載されていますので、現在は本オプション群は未チェック状態で構いません。

![Importer-SS6PU-CheckingVersion](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/CheckingSSxxVersion.jpg)

### <a name="Group-CheckingVersion-SSPJ">SSPJ(Project)
### <a name="Group-CheckingVersion-SSCE">SSCE(CellMap)
### <a name="Group-CheckingVersion-SSAE">SSAE(Animation)
### <a name="Group-CheckingVersion-SSEE">SSEE(Effect)


## <a name="Group-Advanced"> 高度(Advanced)なオプション
基本的に本オプション群はみだりに変更しないでください。  
また、変更する際でもSS6PUの詳細な仕様を十分に理解してから行うようにしてください（設定を間違えると誤動作などを起こす可能性があるオプション群です）。  

![Importer-SS6PU-AdvancedOverview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_Overview.jpg)

- [「Naming Assets」オプション](#Group-Advanced-NamingAssets)
- [「Naming Asset-Folders」オプション](#Group-Advanced-NamingAssetFolders)
- [「Attribute data Packing」オプション](#Group-Advanced-AttributePacking)


### <a name="Group-Advanced-NamingAssets">「Naming Assets」オプション
各データのアセット名を付ける際に、データ種別やsspj名を接頭語として付与するためのオプション群です。  
主に、アセットバンドルなどにデータを格納する際に名前が重複しないようにするためのものですが、初期設定の段階で基本的には重複しないように設定されています（基本的に変更する必要のないオプションです）。  
通常の使用方法では回避できないアセットバンドルへの格納状態などを制御する際に使用してください。

![Importer-SS6PU-AdvancedNamingAssets](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_NamingAssets.jpg)

### <a name="Group-Advanced-NamingAssets-Texture">Texture
### <a name="Group-Advanced-NamingAssets-PrefabAnimation">Prefab-Animation
### <a name="Group-Advanced-NamingAssets-PrefabEffect">Prefab-Effect
### <a name="Group-Advanced-NamingAssets-DataCellMap">Data-CellMap
### <a name="Group-Advanced-NamingAssets-DataAnimation">Data-Animation
### <a name="Group-Advanced-NamingAssets-DataEffect">Data-Effect
### <a name="Group-Advanced-NamingAssets-MaterialAnimation">Material-Animation
### <a name="Group-Advanced-NamingAssets-MaterialEffect">Material-Effect


### <a name="Group-Advanced-NamingAssetFolders">「Naming Asset-Folders」オプション
各データ別の格納サブフォルダ名を変更することができるオプション群です。  
本グループも[「Naming Assets」オプション](#Group-Advanced-NamingAssets)と同様に、特殊な格納状態が必要になった時以外は変更する必要のないオプションです。  

![Importer-SS6PU-AdvancedNamingAssetFOlders](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_NamingAssetFolders.jpg)

### <a name="Group-Advanced-NamingAssetFolders-Texture">Texture
### <a name="Group-Advanced-NamingAssetFolders-PrefabAnimation">Prefab-Animation
### <a name="Group-Advanced-NamingAssetFolders-PrefabEffect">Prefab-Effect
### <a name="Group-Advanced-NamingAssetFolders-DataCellMap">Data-CellMap
### <a name="Group-Advanced-NamingAssetFolders-DataAnimation">Data-Animation
### <a name="Group-Advanced-NamingAssetFolders-DataEffect">Data-Effect
### <a name="Group-Advanced-NamingAssetFolders-MaterialAnimation">Material-Animation
### <a name="Group-Advanced-NamingAssetFolders-MaterialEffect">Material-Effect


### <a name="Group-Advanced-AttributePacking">「Attribute data Packing」オプション
アニメーションの各アトリビュートデータの格納形式を変更するためのオプション群です。  
このオプションは、変更に際して相当なSS6PUの仕様への理解が必要になります。  
各アトリビュートに対して使用不可能なデータ形式は選択できないようになっていますが、これらのデータ格納形式はデータの大きさやパフォーマンスに直結しますので、特段の理由とSS6PUへの理解がない限り操作しないでください。  
一応、こちらに各格納形式の特性を記載しておきます。

![Importer-SS6PU-AdvancedAttributePacking](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/SS6PU/Advanced_AttributeDataPacking.jpg)

### <a name="Group-Advanced-AttributePacking-Status">[Common]Status
### <a name="Group-Advanced-AttributePacking-Position">[Common]Position
### <a name="Group-Advanced-AttributePacking-Rotation">[Common]Rotation
### <a name="Group-Advanced-AttributePacking-Scaling">[Common]Scaling
### <a name="Group-Advanced-AttributePacking-ScalingLocal">[Common]ScalingLocal
### <a name="Group-Advanced-AttributePacking-RateOpacity">[Common]RateOpacity
### <a name="Group-Advanced-AttributePacking-PartsColor">[Common]PartsColor
### <a name="Group-Advanced-AttributePacking-PositionAnchor">[Common]PositionAnchor
### <a name="Group-Advanced-AttributePacking-RadiusCollision">[Common]RadiusCollision
### <a name="Group-Advanced-AttributePacking-UserData">[Common]UserData
### <a name="Group-Advanced-AttributePacking-Instance">[Common]Instance
### <a name="Group-Advanced-AttributePacking-Effect">[Common]Effect
### <a name="Group-Advanced-AttributePacking-PlainCell">[Plain]Cell
### <a name="Group-Advanced-AttributePacking-PlainSizeForce">[Plain]SizeForce
### <a name="Group-Advanced-AttributePacking-PlainVertexCorrection">[Plain]VertexCorrection
### <a name="Group-Advanced-AttributePacking-PlainOffsetPivot">[Plain]OffsetPivot
### <a name="Group-Advanced-AttributePacking-PlainPositionTexture">[Plain]PositionTexture
### <a name="Group-Advanced-AttributePacking-PlainScalingTexture">[Plain]ScalingTexture
### <a name="Group-Advanced-AttributePacking-PlainRotationTexture">[Plain]RotationTexture
### <a name="Group-Advanced-AttributePacking-FixIndexCellMap">[Fix]IndexCellMap
### <a name="Group-Advanced-AttributePacking-FixCoordinate">[Fix]Coordinate
### <a name="Group-Advanced-AttributePacking-FixUV0">[Fix]UV0
### <a name="Group-Advanced-AttributePacking-FixSizeCollision">[Fix]SizeCollision
### <a name="Group-Advanced-AttributePacking-FixPivotCollision">[Fix]PivotCollision


