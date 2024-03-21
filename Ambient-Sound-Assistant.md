# 概要

AudioSourceの距離減衰は通常、球状にしか設定できません。そのため、細長かったり複雑な形状をした音の発生源を表現しようとすると、大量のAudioSourceを置く必要がありました。  
このギミックは、距離減衰開始範囲の形状を、指定したコライダーの形に拡張できます。これにより、AudioSourceの設置数を節約する事が出来ます。  

副産物として、 `Vector3 viewPointPosition` , `Quaternion viewPointRotation` 変数をそれぞれ持つUdonBehaviourに対して、ローカルプレイヤーのビューポイントが更新される度にその座標を渡してくれる一元管理ギミックが入っています。(PostLateUpdate()を分散したくなかったので)  

![image](https://github.com/mimyquality/FukuroUdon/assets/86596687/684711a0-453b-42f7-b10c-7d6b7d8273ee)

## 導入手順

[[Installation|Installation]]

## 使い方

このギミックは、指定したコライダーの範囲内で、指定した `Audio Source` コンポーネントをオブジェクトごと受け取った座標に動かす `Flexible Spatial Audio` コンポーネントと、 `Flexible Spatial Audio` にローカルプレイヤーのビューポイント座標を渡す `View Point Tracker` コンポーネントで構成されています。  
`View Point Tracker` は複数設置しても動きますが、基本的にシーン中に1個だけ置いて使い回してください。  
`Flexible Spatial Audio` は音を設置したいエリアの数だけシーンに追加してください。  

> [!NOTE]
> *Packages > Fukuro Udon > Samples > AmbientSoundAssistant* にサンプルプレハブが入っています。構成の参考にしてください。  
> **Flexible Spatial Audio** を追加したい時は、 *Packages > Fukuro Udon > Runtime > AmbientSoundAssistant > Prefabs* に入っています。

設置した `Flexible Spatial Audio` は全て `View Point Tracker` の *View Point Reveiver* 配列に追加してください。  
`Flexible Spatial Audio` の *Decay Sound* に鳴らしたい `Audio Source` をセットしてください。
ローカルプレイヤーがコライダー範囲 ＋ *Decay Sound* の *Max Distance* ＋ *Effective Range Offset* の範囲内にいる間、 `Audio Source` コンポーネントが有効になります。再生管理はしませんので、 *Play on Awake* にチェックを入れておいてください。  

> [!NOTE]
> ローカルプレイヤーがコライダーより内側に居る間は、常にビューポイントにピッタリ重なった状態になります。Volumetric Radiusを0.2～0.5くらい入れておくのを推奨します。  
> *Innner Sound* にも `Audio Source` をセットしている場合は、ローカルプレイヤーがコライダーの内側にいる間、 *Innner Sound* が有効になり、 *Decay Sound* が無効になります。そのため、 *Innner Sound* は **2Dオーディオ設定** にしておくことを推奨します。

*Area* 配列には `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convexをオンにした`Mesh Collider` がセット可能です。一つ以上セットしてください。  
複数セットすると一つの複合コライダーとして計算します。  

> [!NOTE]
> コライダーは範囲内かの計算にのみ使っているため、有効である必要はありますが衝突判定は不要です。そのため、「**UI**」レイヤーに設定することを推奨します。  

![image](https://github.com/mimyquality/FukuroUdon/assets/86596687/01f34ecc-81db-4880-a0df-c6b2d60063dc)

## 高度な使い方

### View Point Tracker

*View Point Receiver* 配列には `IViewPointReceiver` を継承したU#コンポーネントをセットすることができ、下記メソッドに、ローカルプレイヤーのビューポイント座標を毎フレーム送信します。  

```csharp
public override void ReceiveViewPoint(Vector3 position, Quaternion rotation) { }
```

publicな *viewPointPosition* 変数(Vector3型)を持つ *UdonBehaviour* コンポーネントを *Position Receiver* 配列にセットすると、ビューポイント座標に変化があったフレーム毎に、その変数にビューポイント座標を書き込みます。  
同様に、publicな *viewPointRotation* 変数(Quaternion)を持つ *UdonBehaviour* コンポーネントを *Rotation Receiver* 配列にセットすると、ビューポイントの向きに変化があったフレーム毎に、その変数にビューポイント回転を書き込みます。  

### Flexible Spatial Audio

以下のパラメーターがあります。  

- Decay Sound ： ここにセットした `Audio Source` がAreaにセットしたコライダーの範囲で、ローカルプレイヤーのビューポイントに最接近します。  
- Inner Sound ： (オプション)Areaにセットしたコライダーの範囲にローカルプレイヤーのビューポイントがある間、ここにセットした `Audio Source` が有効になり、Decay Soundの `Audio Source` が無効になります。また、Innner Soundもローカルプレイヤーのビューポイントに最接近します。  
- Effective Range Offset ： 負荷対策のため、ローカルプレイヤーのビューポイントが最寄りAreaコライダー接面から「Decay Sound の Max Distance ＋ Effective Range Offset」距離以上離れている間、Decay Soundの `Audio Source` を無効にします。  
- Area ： `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convexをオンにした`Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。
