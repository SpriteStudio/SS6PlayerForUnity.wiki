インポータの「Convert To Unity-Native」は、SpriteStudio6のデータをUnityの基本機能で近似の結果を得られるように変換インポートするためのモードです。
- 通常パーツ: Sprite
- マスクパーツ: SpriteMask
- メッシュパーツ: SkinnedMesh / Mesh
- root/NULLパーツ/ボーン・ジョイントパーツ: 通常のGameObject
- アニメーションデータ: AnimationClip

に変換されます。  
「Convert To Unity-Native」モードには、下記のオプション群があります。

![Importer-UnityNative-Overview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/Overview.jpg)

- [「Caution」](#Group-Caution)
- [「Basic」オプション](#Group-Basic)
- [「Collider」オプション](#Group-Collider)
- [「Overwrite Confirm」オプション](#Group-OverwriteConfirm)
- [「Checking SSxx Version」オプション](#Group-CheckingSSxxVersion)
- [ 高度(Advanced)なオプション](#Group-Advanced)

上記の中で、注意していただきたいのが「高度(Advanced)なオプション」の中にあるオプション群です。  
基本的に「高度(Advanced)なオプション」の中にあるオプション群は、通常の状態で使用している分には設定を変更する必要のないオプション群です。  
これらの値を変更する時には、十分な注意を払うようにしてください。

## <a name="Caution-TrackingAssets">再インポート時の注意について
「Convert To Unity-Native」モードには、（「SpriteStudio6」モードのように）「Tracking Assets（使用しているアセットを追跡して、フォルダなどが移動していても、格納場所を特定して上書する機能）」がありません（都合、パス名での追跡のみしか対応できないためです）。  
つまり、インポートした状態から
- [プロジェクトフォルダ作成の設定](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Basic-CreateProjectFolder)
- [ファイル接頭設定](#Group-Advanced-NamingAssets)
- [サブフォルダ構造](#Group-Advanced-NamingAssetFolders)

などを変更してしまった場合、その変更した後のアセットを追跡することができないため、再インポート時に設定されている内容を使用したパス名で新規にデータが作られてしまいます。  
その点に、十分に注意してください。  

## <a name="Group-Caution">「Caution」
本項目には、本モードを使用する上での注意点が記載されています。  
原則、[こちらに記載してある内容](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%81%94%E6%B3%A8%E6%84%8F#Caution-Convert-To-Unity-Native)と同じです。

## <a name="Group-Basic">「Basic」オプション
このグループには、基本的なインポート状態を設定するためのオプションがまとめられています。

![Importer-UnityNative-Basic](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/Basic.jpg)

### <a name="Group-Basic-CreateControlPrefab">Create Control-Prefab
[「SpriteStudio6」モードの同名のオプション](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Basic-CreateControlPrefab)と同じ働きをします。  

### <a name="Group-Basic-CreateProjectFolder">Create Project Folder
[「SpriteStudio6」モードの同名のオプション](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Basic-CreateProjectFolder)と同じ働きをします。  

### <a name="Group-Basic-InvisiblePartsToHide">"Invisible" part to "Hide" attribute
[「SpriteStudio6」モードの同名のオプション](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Basic-InvisiblePartsToHide)と同じ働きをします。  

### <a name="Group-Basic-Create-AssetHolder">Create Asset-Holder
チェックされている場合、インポートしたアニメーション用プレハブのRootに位置するGameObjectに「同じssaeに入っていたアニメーションを変換したアニメーションクリップ」をテーブルにまとめて格納するスクリプトを付加します（これを「アセットホルダ」と呼称しています）。  
アニメーションクリップは原則「ac_(ssae名)_(アニメーション名)」の名前で格納されますが、アニメーションが多くなると判別が大変になります。  
また、対応したPrefab（アニメーションクリップが前提としているGameObjectやコンポーネントの構成と同じ構成を持つPrefabなど）に割り当てないとアニメーションが正常に再生されないため、使用できるデータを一目できるようにするために設置されています。  
原則、本オプションはチェックしておくことを推奨します。  

## <a name="Group-Collider">「Collider」オプション
このグループには、「当たり判定」データをインポートする時の設定を行うためのオプションがまとめられています。  
[「SpriteStudio6」モードの同名のグループ](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Collider)と同じ内容・機能になります。  
  
ただし、現在、「Convert To Unity-Native」モードは「当たり判定」に対応していないため、本グループの設定群は効果しません。  
将来にバージョンアップして「当たり判定」に対応した時のために本グループが設置されています。

## <a name="Group-OverwriteConfirm">「Overwrite Confirm」オプション
このグループには、データを更新インストールする際にデータの上書きの確認を行うかどうかのオプションがまとめられています。  
[「SpriteStudio6」モードの同名のグループ](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-OverwriteConfirm)と同じ内容・機能になります。  

## <a name="Group-CheckingSSxxVersion">「Checking SSxx Version」オプション
このグループには、データのバージョンチェックを行って対応していないデータの無効バージョンのチェックなどを行うかどうかのオプションがまとめられています。  
[「SpriteStudio6」モードの同名のグループ](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-CheckingSSxxVersion)と同じ内容・機能になります。  

## <a name="Group-Advanced"> 高度(Advanced)なオプション
基本的に本オプション群はみだりに変更しないでください。  
また、変更する際でもUnity及び本モードの動作仕様を十分に理解してから行うようにしてください（設定を間違えると誤動作などを起こす可能性があるオプション群です）。  

![Importer-UnityNative-AdvancedOverview](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/Advanced_Overview.jpg)

- [「Naming Assets」オプション](#Group-Advanced-NamingAssets)
- [「Naming Asset-Folders」オプション](#Group-Advanced-NamingAssetFolders)
- [「Preset Material」オプション](#Group-Advanced-PresetMaterial)

### <a name="Group-Advanced-NamingAssets">「Naming Assets」オプション
各データのアセット名を付ける際に、データ種別やsspj名を接頭語として付与するためのオプション群です。  
[「SpriteStudio6」モードの同名のグループ](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Advanced-NamingAssets)と同じ内容・機能になります（設定できる項目が違うだけです）。  
  
現在設定されているモード以外のモードの設定は操作できません。

![Importer-UnityNative-AdvancedNamingAssets](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/Advanced_NamingAssets.jpg)

#### <a name="Group-Advanced-NamingAssets-AddSSPJName">Add SSPJ-Name
インポートしたSpriteStudio6のプロジェクト（sspj）のファイル名を追加します。

#### <a name="Group-Advanced-NamingAssets-Texture">Texture
テクスチャに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-PrefabSprite2D">Prefab-Sprite2D
アニメーション（をSpriteに変換した）プレハブに付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-PrefabParticle">Prefab-Particle
エフェクト（をParticle-Systemに変換した）プレハブに付ける接頭句を指定します（空欄にすると何も付与しません）。  
現在、本モードはエフェクトをパーティクルに変換する機能には対応していませんが、将来的に対応する場合のために設置されています。

#### <a name="Group-Advanced-NamingAssets-DataCellMap">Data-CellMap
セルマップの静的データに付ける接頭句を指定します（空欄にすると何も付与しません）。  
現在、本モードはセルマップを変換した専用のデータファイルを持っていません（Textureに直接セル情報を定義しています）が、将来的に何か専用のデータファイルを作成する必要が出た時のために設置されています。

#### <a name="Group-Advanced-NamingAssets-AnimationClip">Animation-Clip
アニメーションの静的データ（アニメーションクリップ）に付ける接頭句を指定します（空欄にすると何も付与しません）。

#### <a name="Group-Advanced-NamingAssets-MaterialSprite2D">Material-Sprite2D
アニメーション用マテリアルに付ける接頭句を指定します（空欄にすると何も付与しません）。
現在、本モードはマテリアルを専用に生成しません（SS6PUのフォルダ内に入っているターゲット合成用マテリアルを使用します）が、将来的に何か専用のマテリアルを作成する必要が出た時のために設置されています。

#### <a name="Group-Advanced-NamingAssets-MaterialParticle">Material-Particle
エフェクト用マテリアルに付ける接頭句を指定します（空欄にすると何も付与しません）。
現在、本モードはエフェクトの変換には対応していません。  
また、マテリアルを専用に生成しませんが、将来的に何か専用のマテリアルを作成する必要が出た時のために設置されています。

### <a name="Group-Advanced-NamingAssetFolders">「Naming Asset-Folders」オプション
各データ別の格納サブフォルダ名を変更することができるオプション群です。  
[「SpriteStudio6」モードの同名のグループ](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%82%BF%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A7%A3%E8%AA%AC%EF%BC%88%E3%80%8CSpriteStudio6%E3%80%8D%E3%83%A2%E3%83%BC%E3%83%89%EF%BC%89#Group-Advanced-NamingAssetFolders)と同じ内容・機能になります（設定できる項目が違うだけです）。  
  
本グループも[「Naming Assets」オプション](#Group-Advanced-NamingAssets)と同様に、特殊な格納状態が必要になった時以外は変更する必要のないオプションです。  

![Importer-UnityNative-AdvancedNamingAssetFolders](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/Advanced_NamingAssetFolders.jpg)

#### <a name="Group-Advanced-NamingAssetFolders-Texture">Texture
テクスチャを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-PrefabSprite2D">Prefab-Sprite2D
アニメーション（をSpriteに変換した）プレハブを格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-PrefabParticle">Prefab-Particle
エフェクト（をParticle-Systemに変換した）プレハブを格納するサブフォルダ名を指定します。  
現在、本モードはエフェクトをパーティクルに変換する機能には対応していませんが、将来的に対応する場合のために設置されています。

#### <a name="Group-Advanced-NamingAssetFolders-AnimationClip">Animation-Clip
アニメーションの静的データ（アニメーションクリップ）を格納するサブフォルダ名を指定します。

#### <a name="Group-Advanced-NamingAssetFolders-MaterialSprite2D">Material-Sprite2D
アニメーション用マテリアルを格納するサブフォルダ名を指定します。  
現在、本モードはマテリアルを専用に生成しません（SS6PUのフォルダ内に入っているターゲット合成用マテリアルを使用します）が、将来的に何か専用のマテリアルを作成する必要が出た時のために設置されています。

#### <a name="Group-Advanced-NamingAssetFolders-MaterialParticle">Material-Particle
エフェクト用マテリアルを格納するサブフォルダ名を指定します。  
現在、本モードはエフェクトの変換には対応していません。  
また、マテリアルを専用に生成しませんが、将来的に何か専用のマテリアルを作成する必要が出た時のために設置されています。

### <a name="Group-Advanced-PresetMaterial">「Preset Material」オプション
アニメーションのターゲット合成に使用するマテリアルを設定するためのオプション群です。  
それぞれの合成方式用に専用のシェーダを結びつけたマテリアルが設定されています（デフォルト状態のマテリアル群は「Assets/SpriteStudio6/Material/UnityNative/」の中にオリジナルが格納されています）。  
ここにデフォルト以外のマテリアルを設定することによって、インポート時に独自のシェーダを割り当てることができます。  
  
ただし、代替となるマテリアルに割り当てるシェーダは、SS6PUが「Convert To Unity-Native」モード専用に持っているシェーダ（「Custom/SpriteStudio6/UnityNative/Sprite/～」）と機能・プロパティ名（及びその変数型と対値の振る舞い）が互換である必要がありますので、独自で作成する時にはその点に注意を払ってください（互換性がないシェーダを使用した場合、表示が正常な結果にならない可能性が非常に高くなります）。  
  
この項目に指定されているマテリアルは、（SS6PUモードの同名項目のマテリアルと異なり）そのまま描画で使用されるマテリアルです。  
  
標準状態で割り当ててあるシェーダは、  
Unity標準の「Sprites/Default」シェーダ  
「SS6PUプレーヤー」のシェーダ（Custom/SpriteStudio6/SS6PU/Sprite/～）相当  
の仕様を併せ持っています。  

![Importer-UnityNative-AdvancedPresetMaterial](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/Advanced_PresetMaterial.jpg)

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchMix">[Sprite]Mix
（バッチング許可用）「ミックス」に使用するマテリアルです。  
※「バッチング許可用」は、（頂点変形やパーツカラーなどの機能を使用していない）通常パーツの描画に使用される（Unityの動的バッチングを許可した）マテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchAdd">[Sprite]Add
（バッチング許可用）「加算（Add）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchSub">[Sprite]Sub
（バッチング許可用）「減算（Subtract）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchMul">[Sprite]Mul
（バッチング許可用）「アルファ乗算（Multiple）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchMulNA">[Sprite]MulNA
（バッチング許可用）「乗算（Multiple-NonAlpha）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchScr">[Sprite]Scr
（バッチング許可用）「スクリーン（Screen）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchExc">[Sprite]Exc
（バッチング許可用）「除外（Exclude）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeBatchInv">[Sprite]Inv
（バッチング許可用）「反転（Inverse）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchMix">[Sprite]Mix
（バッチング禁止用）「ミックス」に使用するマテリアルです。  
※「バッチング禁止用」は、（頂点変形やパーツカラーなどの機能を使用しているため）Unityの動的バッチングが行われると不都合が生じてしまうパーツの描画に使用されるマテリアルです（動的バッチングを禁止指定しています）。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchAdd">[Sprite]Add
（バッチング禁止用）「加算（Add）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchSub">[Sprite]Sub
（バッチング禁止用）「減算（Subtract）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchMul">[Sprite]Mul
（バッチング禁止用）「アルファ乗算（Multiple）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchMulNA">[Sprite]MulNA
（バッチング禁止用）「乗算（Multiple-NonAlpha）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchScr">[Sprite]Scr
（バッチング禁止用）「スクリーン（Screen）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchExc">[Sprite]Exc
（バッチング禁止用）「除外（Exclude）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeNonBatchInv">[Sprite]Inv
（バッチング禁止用）「反転（Inverse）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshMix">[Mesh]Mix
メッシュパーツ用「ミックス」に使用するマテリアルです。  

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshAdd">[Mesh]Add
メッシュパーツ用「加算（Add）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshSub">[Mesh]Sub
メッシュパーツ用「減算（Subtract）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshMul">[Mesh]Mul
メッシュパーツ用「アルファ乗算（Multiple）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshMulNA">[Mesh]MulNA
メッシュパーツ用「乗算（Multiple-NonAlpha）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshScr">[Mesh]Scr
メッシュパーツ用「スクリーン（Screen）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshExc">[Mesh]Exc
メッシュパーツ用「除外（Exclude）」に使用するマテリアルです。

#### <a name="Group-Advanced-PresetMaterial-UnityNativeMeshInv">[Mesh]Inv
メッシュパーツ用「反転（Inverse）」に使用するマテリアルです。

***

## <a name="After-Put-Animation">アニメーションをシーン配置後に必要な作業
「Convert To Unity-Native」モードでインポートしたデータは、再生するために追加の手順が必要です。  
「インポートしたアニメーションクリップを割り当てる」作業になります。  
  
ここでは[「Create Control-Prefab」](#Group-Basic-CreateControlPrefab)と[「Create Asset-Holder」](#Group-Basic-Create-AssetHolder)を、双方ともチェックした状態を前提に解説します。

### プレハブをシーンに設置する

![InitialPlay-UnityNative-AddStep01](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/PlayAnimator_Step01.jpg)

これは、直前までの作業と同じです（サンプルのssae名が「dash」から「jump」に変わっているのは見逃してください）。  
制御用プレハブをシーンに置いた後、そのひとつ下（子）を開くと、rootパーツに相当するGameObjectがあり・そこに「Script_SpriteStudio6_HolderAssetUnityNative」というコンポーネントが付いているのが解ります（「Create Asset-Holder」をチェックしていない場合は、このコンポーネントはないので、次の対応するアニメーションクリップを探す作業は人力で行う必要があります）。  

### アニメーションクリップを発見する

![InitialPlay-UnityNative-AddStep02](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/PlayAnimator_Step02.jpg)

「Script_SpriteStudio6_HolderAssetUnityNative」は「アセットホルダ」という呼称をしていますが、「Unity-Nativeモードでインポートしたデータで、同じssae内に入っているアニメーションのアニメーションクリップをまとめて置いてある」コンポーネントになります（AnimationClipはそのデータが対応したGameObject構成でないと正常に動作しないため、解り易くするためにアセットホルダを設置してあります）。  
余談: ウィンドウの幅が足りなくて、コンポーネント名が切れてしまっているのは、さらッと流して下さいますようお願いします。  
  
そのアセットホルダの中の希望のアニメーションクリップをクリックすると、そのアニメーションクリップがプロジェクトウィンドウの中で点灯しますので、格納場所の発見が容易になります。  
このアニメーションクリップをプレハブに割り当てることになります。  
  
アニメーションクリップは、原則「ac_（ssaeファイル名）_（アニメーション名）」の名称になっています（もしアセットホルダを作らない設定だった場合には、「（インポート指定したフォルダ）/（sspj名）/DataAnimationClip」の中に格納されていますので、そこを捜索してください）。

### アニメーションクリップをドラッグ＆ドロップする

![InitialPlay-UnityNative-AddStep03](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/PlayAnimator_Step03.jpg)

一番簡単にUnity上で再生してみる方法としては、発見したアニメーションクリップをドラッグして、先程のアセットホルダが付いていたGameObjectにドロップすることです。  
簡易的にAnimatorコンポーネントが付いて・アニメーションが設定されます。  
  
アセットホルダが付いているGameObject（rootパーツに相当）以外にドロップすると、アニメーションデータの中に記録されているGameObjectの関係性と、実際のGameObjectの関係とが狂ってしまうため、正常にアニメーションが再生できませんので、注意してください。

### Animatorができたら完了です

![InitialPlay-UnityNative-AddStep04](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/images/Importer/UnityNative/PlayAnimator_Step04.jpg)

ドロップすると、簡易的にAnimatorコンポーネントが付加されて、Projectウィンドウの中にそのAnimatorオブジェクトのデータが作成されたはずです。  
この状態になったら、あとは再生ボタンを押せば、SceneやGameウィンドウでアニメーションが再生されます。  
  
ここで何も表示されない場合は、[こちらの項目をチェックしてみてください](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F#Setting-nodisplay)。

※制御用プレハブの役割と有無の差については、[こちらの解説を参照してください](https://github.com/SpriteStudio/SS6PlayerForUnity/wiki/%E3%82%A2%E3%83%8B%E3%83%A1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%86%8D%E7%94%9F#ControlPrefab)。
  
「Convert To Unity-Native」モードで、この追加手順が必要な理由については、[こちらを参照してください。](#Notes-ComponentAnimator)

***

## <a name="Notes-ComponentAnimator">Animatorコンポーネントが付いていない理由について
「Convert To Unity-Native」モードは、インポート直後にはアニメーション（クリップ）を再生するためのコンポーネントが付加されていません。  
そのため、再生するにはどのような形でかアニメーションクリップを再生するためのコンポーネントを付加する必要があります。  
  
付加するGameObjectは（Animatorで再生する場合）
- （「Create Control-Prefab」で制御用オブジェクトを作る設定の場合）制御用オブジェクトの直下にあるGameObject
- （制御用オブジェクトがない場合）「PrefabSprite」フォルダのPrefabの最親GameObject

になります。
  
インポート直後から当該GameObjectにAnimatorコンポーネントを付加していない理由については、「アニメーションクリップを再生する方法が多岐に渡るため、下手に付けてしまうとかえって不便になる」ためとなります。  
アニメーションを再生する方法として、大きく分けると下記のような形が考えられると思います。
- Animatorコンポーネント（Mecanim）を使用して・ステートマシンを構成して再生する。
- Animatorコンポーネントと独自のスクリプトを組み合わせて再生する。
- Animation（レガシー）コンポーネントで再生する。  
※ただし、SS6PUの出力するAnimationClipはAnimationでは再生できないはずです。
- [「SimpleAnimation」](https://github.com/Unity-Technologies/SimpleAnimation)などのAnimator代替コンポーネントを使用して再生する。

これらの派生まで含めると、制限も仕様も異なり、Animatorだけに限っても初期状態でステートマシン管理下にアニメーションクリップを配置してしまうのが得策とならない場合も多く存在します。  
そのため、アニメーションクリップの運用時点から、使用者の都合で制御していただくために、初期状態でアニメーションクリップをプレハブに割り当てておりません。  
  
何卒ご了承とご理解の程、お願い致します。
