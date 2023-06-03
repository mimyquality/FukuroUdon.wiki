## 概要

`VRC Object Sync` コンポーネントはアタッチするだけでいい感じに同期してくれますが、 *ContinuousSync(連続通信)* のため、大量に設置すると通信量がパンクして同期に支障が出る事があります。また、 *ManualSync(手動通信)* のUdonスクリプトと相性が悪い事が知られています。  
これは *ManualSync* な `VRC Object Sync` として置き換える事を目指したU#スクリプトで、オブジェクトにアタッチするだけでTransformの位置、回転、スケールの変更が自動的に同期されるようになります。  
Transformの変更はオブジェクトのオーナーの元でチェックされ、Transformに変更があった時だけ非オーナーに同期が走るようになっています。もちろんLater-joinerにも同期します。

## パッケージ内容

- Manual ObjectSyncギミック
- 同期オブジェクト専用 一括位置リセットスイッチ

## 使い方

ManualObjectSyncを付けたいオブジェクトをHierarchyから選択し、「Add Comppnent」から `Manual Object Sync` を検索してアタッチしてください。  
このコンポーネントを付けると、オブジェクトのオーナーが一定間隔でTransformに変動があるかをチェックし、変動があれば同期します。

![manualobjectsyncaddcomponent](https://user-images.githubusercontent.com/86596687/196473833-1508a851-256b-4e2a-9c7a-59ed174f622c.png)

一緒に `Rigidbody` が付いている場合は *Kinematic* 、 *Gravity* の同期的制御もできるようになっています(ただし、非オーナーは同期の都合上 `Is Kinematic` が強制オンにされます)。  
一緒に `VRC Pickup` が付いている場合は、ピックアップしたプレイヤーがオブジェクトのオーナーになり、ピックアップしている間は手ボーンからの相対位置を同期し、手への追従処理をローカルで計算するようになっています。そのため `VRC Object Sync` と比べて最低限の通信量で、かつ滑らかに位置同期します。  
デスクトップモードで
*ManualSync* 同期のため、一緒に他の *ManualSync* な `UdonBehaviour` 、U#スクリプトをアタッチする事が可能です。  

※ `Rigidbody` の `Is Kinematic` がオフでも同期しようとはしますが、スムージング機能はありません。常時動き続けるようなオブジェクトには `VRC Object Sync` の使用を検討してください。  
※ アバターをHideやFallbackしていたり、PC⇔Quest間などで異なるアバターが見えている場合、ピックアップ中の位置や向きがズレて見える事がありますが、ドロップすると正確な位置に同期します。  

### 位置一括リセットスイッチ
サンプルに位置一括リセットスイッチのプレハブが入っています。  
インタラクトすると `Reset Objects` 配列にセットされた同期オブジェクトを初期位置に戻すギミックです。  
具体的には、 `VRC ObjectSync` や `Manual ObjectSync` 、 `SmartObjectSync` 、または `Respawn()` メソッドを持つUdonスクリプトが付いたオブジェクトのOwnerにRespawn()を実行させます。

## 高度な使い方

### ManualObjectSync

以下の調節用パラメーターがあります。

- Move Check Tick Rate ： オーナーがTransformの変動を確認する周期です。フレーム単位のため、オーナーのfpsに依存します。
- Move Check Space ：Transformの変動チェックを自身のローカル空間で評価するか、ワールド空間で評価するか選択します。
- Respawn Hight Y ： オブジェクトのY座標がこの値以下に落下すると、初期位置に強制リスポーンします。 `VRC Scene Descriptor` の同名パラメーターとは別設定です。

以下のpublicなメソッド・プロパティを持ちます。  オブジェクトのオーナーが実行してください。  
一緒に付いている `Rigidbody` と `VRCPickup` の一部パラメーターは `ManualObjectSync` から変更するようにしてください。変更は同期されます。

| 返り値 | 名前         | 説明                                                                        |
| ------ | ------------ | --------------------------------------------------------------------------- |
| bool   | UseGravity   | `Ridigbody` が一緒に付いている場合、その `Use Gravity` パラメーターを変更します。  |
| bool   | IsKinematic  | `RigidBody` が一緒に付いている場合、その `Is Kinematic` パラメーターを変更します。 |
| bool   | Pickupable   | `VRC Pickup` が一緒に付いている場合、その `Pickupable` パラメーターを変更します。  |
| void   | Respawn()    | オブジェクトを初期位置に強制移動させます。                                  |
| void   | ResetScale() | オブジェクトのスケールを初期サイズに変更します。                            |

## サンプル

以下のワールドにサンプルを設置しています。
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b