## 概要

## パッケージ内容

## 使い方

## 高度な使い方

## サンプル

以下のワールドにサンプルを設置しています。
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b


VRC Object Syncコンポーネントはアタッチするだけでいい感じに同期してくれますが、ContinuousSyncのため、大量に設置すると通信量がパンクして同期に支障が出る事があります。また、ManualSyncモードのUdonスクリプトと相性が悪い事が知られています。
これはManualSyncなVRC Object Syncとして置き換える事を目指したU#スクリプトで、オブジェクトにアタッチするだけで自動的にTransformの位置、回転、スケールがOwnerに同期するようになります。
一緒にRigidbodyが付いている場合はKinematic、Gravityの同期的制御もできるようになっています(ただし、非Ownerは同期の都合上Kinematicが強制オンにされます)。
一緒にVRC Pickupが付いている場合は、ピックアップしているプレイヤーの持っている手の位置を基準にローカル計算で追従するため、VRC Object Syncと比べて最低限の通信量で、かつ滑らかに位置同期します。
ManualSync同期のため、一緒に他のManualSyncなUdonBehaviour、U#スクリプトをアタッチする事が可能です。

※RigidbodyのIs Kinematicがオフでもいい感じに同期しようとしますが、常時動き続けるようなオブジェクトにはVRC Object Syncの使用を検討してください。

【内容物】
・Unitypackage
　├Scripts　…UdonSharpスクリプト本体が入っています。
　├ManualObjectSync_sample_kinematic　…サンプルのピックアップ付きプレハブです。
　└ManualObjectSync_sample_gravity　…サンプルのピックアップ付きプレハブです。重力を有効にしています。
・導入手順書
・README

【導入にあたって】
本ギミックはU#1.xで書かれており、U#0.20.3との互換性がありません。Creator Companionよりプロジェクトのマイグレーションが必要です。不可逆変換のため、注意してください。
VCC： https://vrchat.com/home/download

本UnityPackageは Assets > MimyLab > ManualObjectSync に展開されます。

[ManualObjectSyncのパラメーターについて]
・Move Check Tick Rate　…OwnerがTransformの変動をチェックする周期です。単位はフレームなので、Ownerのfpsに依存します。
・Move Check Space　…Transformの変動チェックを自身のローカル空間で評価するか、ワールド空間で評価するか選択します。
・Spawn Hight Y　…オブジェクトのY座標がこの値以下に落下すると、初期位置に強制リスポーンします。

[ManualObjectSyncのメソッド・プロパティについて]
他のUdonノードやU#スクリプトから操作する事で、このオブジェクトを制御できます。変更にはオブジェクトのOwnerである必要があります。
一緒に付いているRigidbodyとVRCPickupの一部パラメーターは、ManualObjectSyncから変更するようにしてください。変更は同期されます。
・(bool)UseGravity　…Ridigbodyが一緒に付いている場合、そのUse Gravityパラメーターを変更します。
・(bool)IsKinematic　…RigidBodyが一緒に付いている場合、そのIs Kinematicパラメーターを変更します。
・(bool)Pickupable　…VRC Pickupが一緒に付いている場合、そのPickupableパラメーターを変更します。
・Respawn()　…オブジェクトを初期位置に強制移動させます。
・ResetScale()　…オブジェクトのスケールを初期サイズに変更します。