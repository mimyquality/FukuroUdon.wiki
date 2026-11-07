# 概要

通常、アバターペデスタルはアバターサムネイルの板ポリが追加表示されます。  
この Prefab を使うと、アバターサムネイルを表示させることなくアバターチェンジさせるスイッチが作れます。あとはそのアバターの3Dモデルを追加してやれば、3Dモデルの見た目をしたアバターペデスタルが作れる、という寸法です。  

高度な使い方として、少しでもアバターギミックをワールド移植し易くなるよう、Animator と連携できるコンポーネントも幾つか用意しています。  

> [!WARNING]
> 他作アバターモデルを使用する場合は、ペデスタル化を含め、アバターの利用規約で許可された使い方か注意してください。  

## 導入手順

[[導入手順|Installation]]

## 使い方

1. *Packages > Fukuro Udon > Samples > BetterAvatarPedestal* フォルダーから **BetterAvatarPedestal_sample** プレハブを Hierarchy にD&Dします。  

   ![image](https://github.com/user-attachments/assets/13706ef8-374f-4235-bce2-79fac43c26c7)

2. Hierarchy に置いたプレハブの中にある **AvatarPedestal** オブジェクトの `VRC Avatar Pedestal` の *Blueprint Id* に、着替えさせたいアバターの Blueprint ID を記入してください。自身がアップロードしたアバターの Blueprint ID は、VRCSDK コントロールパネルの Content Manager タブからコピーできます。アバターの公開設定が public である必要があります。  
   このオブジェクトは**非アクティブのまま**にしておいてください。  

   ![image](https://github.com/user-attachments/assets/53b1486b-8afe-4a51-968f-d75e8e7810c8)

3. プレハブ内にある **AvatarModel** オブジェクトの子としてアバターのモデルを追加してください。  

   ![image](https://github.com/user-attachments/assets/205ab7f5-0189-49b8-859a-b25c05aa1eb8)

   アバターとしてアップロード出来るようセットアップされたアバターは、そのままではワールドプロジェクトに持ち込むことができません。アバタープロジェクトの方で一度 Manual Bake したり、`VRC Avatar Descriptor` 始めとするワールドプロジェクトでは使えないコンポーネントを全てそぎ落としてから、ワールドプロジェクトに持ち込みましょう。  

4. アバターモデルに合わせて、**BetterAvatarPedestal_sample** オブジェクトにある `Capsule Collider` の大きさを調整してください。  
   不要であれば、台座モデル (**VRC_pedestal_udon** オブジェクト) は削除してアバターモデルだけにする事も出来ます。  

> [!TIP]
> ペデスタルのインタラクト判定のアウトライン(水色のアレ)をモデルの輪郭に合わせたい場合、以下を満たす必要があります。  
>
> - モデルが `Mesh Renderer` である (`SkinnedMesh Renderer` でない)
> - モデルの `Batching Static` がオフになっている
>
> 軽量化にもなるため、展示するモデルには以下のツールなどを使い、Mesh Renderer 化することをオススメします。  
> <https://booth.pm/ja/items/1433818>  
>
> つまり、どうしてもボーンやブレンドシェイプアニメーションを入れたい場合、アウトラインはコライダー形状で妥協する事になります。  

## VRChat 内の操作

このギミックはワンクッション置くために、アバターペデスタルをインタラクトするとメニューが表示され、メニューから Yes をインタラクトすることでアバターに着替えるようになっています。  
Prefab 内の **DialogBox** オブジェクトがメニュー本体なので、必要に応じていったんアクティブにして位置調整してから、また非アクティブにしておいてください。  

![image](https://github.com/user-attachments/assets/48c44340-ca14-4f8a-9d4e-76cc96aca004)

## 高度な使い方

アバターギミックからワールドへの転用を少しでも楽にするための補助ギミックを用意しています。  
制約上 `VRC Avatar Parameter Driver` 等の再現が困難なため、シンプルな機構のものに限られます。  

[[Animator Parameter Sync|Manual-ObjectSync#animator-のパラメーター同期コンポーネント]] もあります。  

### Dynamics Parameter Transfer

`Animator` の付いたオブジェクトに付けると、子孫オブジェクトにある全ての Physbone, Contact Receiver, Udon Raycast を走査し、それぞれの状態をパラメーターとして `Animator` に渡します。Animator Controller とパラメーター名、型が一致するように名付けに注意してください。  
アバターのものと違いパラメーター名を決める項目が無いため、オブジェクト名で代替しています。原則**1オブジェクト1コンポーネント**として名付けるようにしてください。  
また、Contact Receiver には仕様上 [`Contact Receiver Information`](#contact-receiver-information) を追加で付ける必要があります。このコンポーネントの [Setup Contacts in Children] ボタンを実行することで、子孫オブジェクトにある全ての Contact Receiver に `Contact Receiver Infomation` コンポーネントを追加してくれます。  

- Physbone
  - `{オブジェクト名}_IsGrabbed` [Bool] : この Physbone が掴まれている間 true
  - `{オブジェクト名}_IsPosed` [Bool] : この Physbone が固定されている間 true
  - `{オブジェクト名}_Angle` [Float] : この Physbone の曲げ角。0°～180° が 0.0～1.0 に換算されます
  - `{オブジェクト名}_Stretch` [Float] : この Physbone の伸び量。最大値に対する割合として 0.0～1.0 に換算されます
  - `{オブジェクト名}_Squish` [Float] : この Physbone の縮み量。最大値に対する割合として 0.0～1.0 に換算されます

パラメーターの詳細は公式ドキュメントを参照ください。  
<https://creators.vrchat.com/common-components/physbones/#options>  

- Contact Receiver
  - `{オブジェクト名}_Constant` [Bool] : この Contact Receiver に一つ以上の Contact Sender が接触中の場合 true
  - `{オブジェクト名}_OnEnter` [Bool] : この Contact Receiver に Contact Sender が *Min Velocity* の速度以上で接触した時に1フレームだけ true
  - `{オブジェクト名}_Proximity` [Float] : この Contact Receiver に最接近している Contact Sender との近接度合い。Radius 半径表面以遠を 0.0 ～ Receiver 中心を 1.0 として換算されます

> [!IMPORTANT]
> アバターのものと違い、Animator Controller にパラメーターを用意しておけば Constant, OnEnter, Proximity を一つの Contact Receiver で同時に取得できますが、Physbone のようにこれらの接尾辞を付ける必要があります。  

- Contact Receiver (Advanced Parameters)
  - `{オブジェクト名}_SenderType` [Int] : この Contact Receiver に最接近している Contact Sender の持ち主タイプを取得します。アバターのものと採番が異なるので注意
    - 0 : Contact Sender が接触していないか、不明なタイプ
    - 1 : アバター
    - 2 : ワールド
  - `{オブジェクト名}_SenderLocalPositionX` [Float] : この Contact Receiver に最接近している Contact Sender の位置を取得します。この Contact Receiver から見たX軸上の相対位置です
  - `{オブジェクト名}_SenderLocalPositionY` [Float] : この Contact Receiver に最接近している Contact Sender の位置を取得します。この Contact Receiver から見たY軸上の相対位置です
  - `{オブジェクト名}_SenderLocalPositionZ` [Float] : この Contact Receiver に最接近している Contact Sender の位置を取得します。この Contact Receiver から見たZ軸上の相対位置です
  - `{オブジェクト名}_SenderLossyScaleX` [Float] : この Contact Receiver に最接近している Contact Sender のX軸のローカルスケール値を取得します
  - `{オブジェクト名}_SenderLossyScaleY` [Float] : この Contact Receiver に最接近している Contact Sender のY軸のローカルスケール値を取得します
  - `{オブジェクト名}_SenderLossyScaleZ` [Float] : この Contact Receiver に最接近している Contact Sender のZ軸のローカルスケール値を取得します
  - `{オブジェクト名}_SenderVelocityX` [Float] : この Contact Receiver に最接近している Contact Sender の速度を取得します。この Contact Receiver から見たX軸上の相対速度です
  - `{オブジェクト名}_SenderVelocityY` [Float] : この Contact Receiver に最接近している Contact Sender の速度を取得します。この Contact Receiver から見たY軸上の相対速度です
  - `{オブジェクト名}_SenderVelocityZ` [Float] : この Contact Receiver に最接近している Contact Sender の速度を取得します。この Contact Receiver から見たZ軸上の相対速度です
  - `{オブジェクト名}_SenderVelocityMagnitude` [Float] : この Contact Receiver に最接近している Contact Sender の速さを取得します。この Contact Receiver から見た相対速さです
  - `{オブジェクト名}_ProximitySpeed` [Float] : この Contact Receiver に最接近している Contact Sender との近接値の単位時間当たりの変化量を取得します

> [!IMPORTANT]
> [Advanced Parameters](https://creators.vrchat.com/common-components/contacts/#advanced-parameters)を取得したい場合は追加で [`Contact Receiver Advanced Information`](#contact-receiver-advanced-information) を付ける必要があります。  
> また、Udon から取れる情報の関係上、全てを再現できていません。悪しからず。  

パラメーターの詳細は公式ドキュメントを参照ください。  
<https://creators.vrchat.com/common-components/contacts/#receiver>  

- Udon Raycast
  - `{オブジェクト名}_Hit` [Bool] : レイが何かに当たっていれば true
  - `{オブジェクト名}_Ratio` [Float] : レイの衝突した位置までの距離を最大距離で割った割合。 0.0～1.0 の範囲
  - `{オブジェクト名}_Distance` [Float] : レイの衝突した位置までの距離。単位 [m]

レイが何にも当たらなかった場合、`{オブジェクト名}_Ratio` および `{オブジェクト名}_Distance` パラメータは次のように動作します。  

- Behaviour On Miss が [Do Nothing] に設定されている場合、レイが最後に何かに当たった時の値を保持します。レイが一度も何かに当たっていない場合は、どちらも0に設定されます。
- Behaviour On Miss が [Snap To Start] に設定されている場合、これらのパラメータはどちらも0に設定されます。
- Behaviour On Miss が [Snap To End] に設定されている場合、Ratio は1に設定され、Distance はこのコンポーネントで許可されているレイキャストの最大移動距離に設定されます。

パラメーターの詳細は公式ドキュメントも参考にしてください。  
<https://creators.vrchat.com/avatars/avatar-components/raycast#raycast-parameters>  

### Contact Receiver Information

仕様上ワールドの Contact Receiver はパラメーターを直接持たないため、パラメーター化するための補助コンポーネントです。  
[`Dynamics Parameter Transfer`](#dynamics-parameter-transfer) に Contact Receiver のパラメーターを拾わせるために必須です。  

このコンポーネント単体でも他の Udon スクリプトから以下のメソッド・プロパティを呼び出して、Contact Receiver のパラメーターをシンプルに取り出す使い方ができます。  

| 返り値               | 名前                                   | 説明                                                                                                                        |
|----------------------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| ContactSenderProxy[] | Senders                                | この Contact Receiver が接触中の Contact Sender の配列を取得します                                                          |
| bool                 | Constant                               | この Contact Receiver に一つ以上の Contact Sender が接触中の場合 true                                                       |
| bool                 | OnEnter                                | `HasStayedSender()` のプロパティ版です                                                                                      |
| float                | Proximity                              | `CalculateProximity()` のプロパティ版です                                                                                   |
| bool                 | HasStayedSender()                      | この Contact Receiver に一つ以上の Contact Sender が接触中の場合 true                                                       |
| float                | CalculateProximity()                   | この Contact Receiver に最接近している Contact Sender との近接度合い。Receiver の 半径表面 0.0～1.0 中心 として換算されます |
| float                | CalculateProximity(VRCContactSender)   | 引数の Contact Sender との近接度合いを返します                                                                              |
| float                | CalculateProximity(ContactSenderProxy) | 引数の Contact Sender との近接度合いを返します                                                                              |

型の詳細は公式ドキュメントを参照ください。  
<https://creators.vrchat.com/common-components/contacts/#udon-access-in-worlds>  

### Contact Receiver Advanced Information

Contact Receiver に[追加されたアバター向けパラメーター](https://creators.vrchat.com/common-components/contacts/#advanced-parameters)を再現するためのコンポーネントです。  
[`Dynamics Parameter Transfer`](#dynamics-parameter-transfer) にこれらのパラメーターを拾わせるために必要です。恒常負荷があるため、必要な Contact Receiver にだけ付けてください。  
Udon から取れる情報の関係上、全てを再現できていません。  

このコンポーネント単体でも他の Udon スクリプトから以下のプロパティを呼び出して、Contact Receiver の追加パラメーターをシンプルに取り出す使い方ができます。

| 返り値        | 名前                    | 説明                                                                                                                         |
|---------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------|
| DynamicsUsage | SenderType              | この Contact Receiver に最接近している Contact Sender の持ち主タイプを取得します。アバターのものと番号の割当が異なるため注意 |
| Vector3       | SenderLocalPosition     | この Contact Receiver に最接近している Contact Sender の位置を取得します。この Contact Receiver からの相対位置です           |
| Vector3       | SenderLossyScale        | この Contact Receiver に最接近している Contact Sender のローカルスケールを取得します                                         |
| Vector3       | SenderVelovity          | この Contact Receiver に最接近している Contact Sender の移動速度を取得します。この Contact Receiver からの相対速度です       |
| float         | SenderVelocityMagnitude | この Contact Receiver に最接近している Contact Sender の速さを取得します。この Contact Receiver からの相対速さです           |
| float         | ProximitySpeed          | この Contact Receiver に最接近している Contact Sender の近接値の変動速度を取得します                                         |
| string[]      | MatchingTags            | この Contact Receiver が接触中の Contact Sender との接触判定となったコリジョンタグの配列を取得します                         |

### Udon Raycast

アバター用に VRCRaycast が実装されたので、それを Udon で再現したものです。  
以下のパラメーターがあります。  

- Root Transform : レイの基準にするオブジェクト。未設定の場合このコンポーネント自身が基準オブジェクトになります。
- Raycast Direction : レイを飛ばす方向。このオブジェクトのローカル空間で設定されます。
- Distance : レイを飛ばす最大距離。
- Apply Transform Scale : レイを飛ばす距離にこのオブジェクトのスケールを適用するか。(Z軸のスケールを適用します)
- Collision Layers : レイが衝突するレイヤー。VRCRaycast とは異なり、カスタム指定のみとなります。

- Result Transform : レイの衝突位置に移動させたいオブジェクトを設定します。
- Apply Rotation : Result Transform の向きを衝突面に沿わせて回転させるか。
- Alignment Axis : 衝突面に対し、この軸が垂直に立つ方向に回転します。Apply Rotation が有効な時のみ機能します。
- Behaviour On Miss : レイが何もヒットしなかった時の Result Transform の挙動。
  - Do Nothing : 何もしません。最後に衝突した位置から動かない事を意味します。
  - Snap to Start : レイの射出位置(このオブジェクトの原点)に移動させます。Apply Rotation が有効な時は回転も合わせます。
  - Snap to Ent : レイが最大距離まで飛んだものとして、その座標まで移動させます。Apply Rotation が有効な時は回転も合わせます。

このコンポーネント単体でも他の Udon スクリプトから以下のメソッド・プロパティを呼び出して、Udon Raycast のパラメーターをシンプルに取り出す使い方ができます。  

| 返り値 | 名前     | 説明                                                                 |
|--------|----------|----------------------------------------------------------------------|
| bool   | Hit      | レイが何かに当たっていれば true                                      |
| float  | Ratio    | レイの衝突した位置までの距離を最大距離で割った割合。 0.0～1.0 の範囲 |
| float  | Distance | レイの衝突した位置までの距離。単位 [m]                               |
