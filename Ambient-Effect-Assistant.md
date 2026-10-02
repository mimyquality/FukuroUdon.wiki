# 概要

ワールドの環境音や演出を更にいい感じにするために、主に主観視点(ビューポイント)を基準に音源の再生位置やメッシュのカリング状態を可変にするギミック群です。  

AudioSource や AudioReverbZone の距離減衰は通常、球状にしか設定できません。そのため、細長かったり複雑な形状をした音の発生源を表現しようとすると、大量の AudioSource を置く必要がありました。  
このギミックは、距離減衰開始範囲の形状を、指定したコライダーの形に拡張できます。これにより、AudioSource の設置数を節約する事ができます。  

一部の視界オーバーライド系シェーダー同士は干渉する事があるため、エリアごとに別々の表示をしたい場合があります。  
このギミックで、指定した境界面やコライダーの範囲内にローカルプレイヤーのビューポイントがある間だけメッシュオブジェクトを表示させられるため、同時に一つの視界オーバーライド系シェーダーだけを適用する、といった運用ができます。  

また、プレイヤーが衝突した時に、衝突したコライダーとの接触点から音やパーティクルを出せるようにするギミックが入っています。  

![image](https://github.com/user-attachments/assets/d7f40925-b2af-48e4-badc-3ca0263a655f)

## 導入手順

[[導入手順|Installation]]

## 使い方

### 距離減衰拡張ギミック

![image](https://github.com/user-attachments/assets/d47fc4f0-8816-4379-8738-ab78e3c01253)

通常球状にしか設定できない AudioSource や AudioReverbZone の距離減衰範囲設定を、コライダーを組み合わせて拡張する目的のギミックです。  
*Packages > Fukuro Udon > Samples > AmbientSoundAssistant* に **Flexible Spatial Audio**, **Flexible ReverbZone** の設定例 Prefab が入っています。  

空のゲームオブジェクトに `Flexible Spatial Audio` コンポーネントをアタッチして、*Decay Sound* に制御したい `Audio Source` をセットしてください。  
ローカルプレイヤーの頭トラッキング座標が Area で指定したコライダー範囲 ＋ *Decay Sound* の *Max Distance* ＋ *Effective Range Offset* の範囲内にいる間、 `Audio Source` コンポーネントが再生され、コライダーの範囲内でローカルプレイヤーの頭トラッキング座標に最接近します。  
ローカルプレイヤーの頭トラッキング座標が Area コライダーの内側に居る間、音量を *Inside Volume Multiplier* の倍率で変更する事が出来ます。Area コライダーの内側に居る間は常に頭トラッキング座標にピッタリ重なった状態になります。よって、Volumetric Radius を0.2～0.5くらい入れておくのを推奨します。  
*Innner Sound* にも `Audio Source` をセットしている場合は、ローカルプレイヤーの頭トラッキング座標がコライダーの内側にいる間、 *Decay Sound* が停止され、代わりに *Innner Sound* が再生されます。そのため、*Innner Sound* は **2Dオーディオ設定** にしておくことを推奨します。  

リバーブ効果範囲を拡張したい場合は、同様に `Flexible Revetb Zone` を設定してください。Area に指定するコライダーは被ってても大丈夫です。  

*Area* 配列には `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convex をオンにした`Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。  

### メッシュ表示切り替えギミック

Unity において、カメラの視界外かを判定しメッシュの描写をスキップする手段としては Occlusion Culling と LOD Group (機能の応用)があります。しかしこれらにはそれぞれ一長一短があります。  
そこで第三の選択肢として、ビューポイントの位置のみを元にメッシュを非表示にするのが、本ギミックの本懐です。例えば、プレイヤーが隔離された部屋から部屋へ移動するのに合わせて表示する物をパッと切り替えたい用途に向きます。  

![image](https://github.com/user-attachments/assets/fceafc1f-8783-4491-9cba-a0b184062ade)

空のゲームオブジェクトに `Area Culling` コンポーネントをアタッチして、表示切り替えをしたいメッシュをセットしてください。  
Renderers 配列には Renderer型(`Mesh Renderer`, `SkinnedMesh Renderer`, `Sprite Renderer`, etc...)がセット可能です。  
GameObjects 配列にはゲームオブジェクトならなんでもセット可能です。  
*Area* 配列には `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convex をオンにした`Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。  
ローカルプレイヤーのビューポイントがこのコライダーの範囲内にある間、セットされたメッシュが有効に、ゲームオブジェクトがアクティブになります。逆に範囲外にある間は無効/非アクティブになります。  
*Include VRC Camera* にチェックを入れると、VRCカメラとドローンが Area コライダーの範囲内にある時にも有効化するようになります。  

囲う必要がなく特定の境界面の片側全てでのみ有効になれば良いメッシュに対しては、 `Boundary Culling` が使えます。  
境界面は、Point にセットしたオブジェクトの座標を基点として、Normal で Point オブジェクト基準の法面を決める形で指定します。例えば(0, 1, 0)では、Y軸が垂線となる平面を境界面として、Y+側が外側となります。  

![image](https://github.com/user-attachments/assets/45c23292-d67c-4220-8809-b06349be35d2)

### UI の距離フェードギミック

![image](https://github.com/user-attachments/assets/6df5d121-bb11-4a8a-bc9b-5beecce3d478)

Unity には [Canvas Group](https://docs.unity3d.com/ja/2022.3/Manual/class-CanvasGroup.html) というコンポーネントがあり、このコンポーネントを付けた Canvas の Alpha値(透明度)などを子孫オブジェクトまで一括で操作することができます。要するに、UI 単位で透明度などを制御できます。  
`Canvas Distance Fade` は、このコンポーネントの *Alpha* と *Interactable* を操作して、UI に対して距離フェードを実現するギミックです。  

任意の UI (`Canvas` オブジェクト)に `Canvas Group` を追加しておきます。空のゲームオブジェクトに `Canvas Distance Fade` をアタッチして、その *Canvas Groups* 配列に `Canvas Group` をセットしていってください。複数の `Canvas Group` をまとめて設定できるため、 `Canvas Distance Fade` を複数設置したり、`Canvas Group` と同じオブジェクトに直接付ける必要はありません。  

距離は `Canvas Group` コンポーネントごとに評価され、`Canvas Group` コンポーネントが付いているオブジェクトの座標からプレイヤーのビューポイントまでの距離で判断します。  
*Fade Start* より近いと Aplha = 1、*Fade End* より遠いと Aplha = 0、*Fade Start* ～ *Fade End* 間にいる間はその位置に応じて Aplha値が線形比例します。  
なお、*Fade Start* > *Fade End* に値を設定すると、*Fade Start* より遠いと Aplha = 1、*Fade End* より近いと Aplha = 0 に反転します。  
また、Alpha値が 0 になっている間は *Interactable* も無効になります。  

### プレイヤー衝突エフェクト発生ギミック

![image](https://github.com/user-attachments/assets/0e5f6b71-be9f-4755-ab10-e12d78614c7c)

*Is Trigger* を有効にしたコライダーに `Impact Effect by Player` コンポーネントを付ける事で、コライダーにプレイヤーが衝突する度に、セットしたプレハブの複製を1つ、衝突地点でアクティブにします。アクティブになったオブジェクトは *Effect Time* で指定した秒数後に非アクティブになり、次の衝突に再利用されます。  
プレハブの中に *Play on Awake* を有効にした `Audio Source` や `Particle System` コンポーネントを含めておくことで、プレイヤーがコライダーに衝突する度に効果音・エフェクトを衝突地点に発生させることができる寸法です。  

追加設定として2つ目のプレハブを設定でき、衝突時のプレイヤーの速度に応じて切り替わるようにできます。  
同時にアクティブにできる個数を *Pool Size* で指定する事ができます。  
*Normal* を(0, 0, 0)以外の値にすることで、この"法面"側から衝突した時のみギミックが発生するようにできます。これは例えば、このギミックを二つ置いて、コライダーの"表面"と"裏面"のどちらから侵入したかで効果音を変えたい、といった時に便利です。  

> [!NOTE]
> セットするプレハブは必ずしもシーンに置いてある必要はありません。Project タブの Prefab ファイルを直接コンポーネントにセットして使う事ができます。  

## 高度な使い方

> [!NOTE]
> Area 配列で範囲指定するコンポーネントにおいて、Area 対象コライダーは範囲内かの計算にのみ使っているため、有効である必要はありますが衝突判定は不要です。そのため、「**UI**」レイヤーにするか Is Trigger にチェックする事を推奨します。  
> *Area is Static* にチェックが入っていると、Area 対象のコライダーが動かない前提で計算するため低負荷になります。この状態で対象コライダーを動的に無効にしたり移動させた場合、移動後に RecalculateAreaBounds() を実行してください。毎フレーム移動するような使い方なら *Area is Static* のチェックは外してください。  

### Flexible Spatial Audio

以下のパラメーターがあります。  

- Decay Sound ： ここにセットした `Audio Source` が Area にセットしたコライダーの範囲で、ローカルプレイヤーの頭トラッキング座標に最接近します。  
- Effective Range Offset ： 負荷対策のため、ローカルプレイヤーの頭トラッキング座標が最寄り Area コライダー接面から「Decay Sound の Max Distance ＋ Effective Range Offset」距離以上離れている間、Decay Sound の `Audio Source` を停止します。  
- Inside Volume Multiplier : ローカルプレイヤーの頭トラッキング座標が Area コライダーの内側にある間、Decay Sound の音量にこの倍率を掛けます。  
- Inside Volume Duration : Area コライダーに侵入した/から出た時の音量の変化を、この時間だけかけてスムージングします。  
- Inner Sound ： (オプション) ローカルプレイヤーの頭トラッキング座標が Area コライダーの内側にある間、ここにセットした `Audio Source` が再生され、Decay Sound の `Audio Source` が停止します。また、Innner Sound もローカルプレイヤーの頭トラッキング座標に最接近します。  
- Area ： `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convex をオンにした `Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。  
- Area is Static : チェックすると、Area 配列にセットしたコライダーは動かないものとして扱います。  

### Flexible Reverb Zone

以下のパラメーターがあります。

- Reverb Zone ： ここにセットした `Audio Reverb Zone` が Area にセットしたコライダーの範囲で、ローカルプレイヤーの頭トラッキング座標に最接近します。  
- Area ： `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convex をオンにした `Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。  
- Area is Static : チェックすると、Area 配列にセットしたコライダーは動かないものとして扱います。  

### Flexible Transform

おまけで、汎用的に使えるバージョンを用意しました。  
以下のパラメーターがあります。  

- Target ： ここにセットしたオブジェクトが Area にセットしたコライダーの範囲で、ローカルプレイヤーの頭トラッキング座標に最接近します。また、頭トラッキングの向きと回転方向(Rotation)が一致します。  
- Position Only ： チェックすると、Transform の位置(Position)のみを制御し、回転方向(Rotation)は動かしません。  
- Inactive Out Of Range ： チェックすると、ローカルプレイヤーの頭トラッキング座標が Active Range で指定した距離以上 Target から離れた時、Target オブジェクトを非アクティブにします。最接近するとアクティブになります。  
- Area ： `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convex をオンにした `Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。  
- Area is Static : チェックすると、Area 配列にセットしたコライダーは動かないものとして扱います。  

### Area Culling

以下のパラメーターがあります。  

- Renderers ： ローカルプレイヤーのビューポイントが Area にセットしたコライダーの範囲内にある間、ここにセットした `Renderer` 系コンポーネントが有効になります。逆にコライダーの範囲外にある間は無効になります。  
- Game Objects ： ローカルプレイヤーのビューポイントが Area にセットしたコライダーの範囲内にある間、ここにセットしたゲームオブジェクトがアクティブになります。逆にコライダーの範囲外にある間は非アクティブになります。  
- Area ： `Sphere Collider`, `Capsule Collider`, `Box Collider`, Convex をオンにした `Mesh Collider` がセット可能です。一つ以上セットしてください。複数セットすると一つの複合コライダーとして計算します。  
- Area is Static : チェックすると、Area 配列にセットしたコライダーは動かないものとして扱います。  
- Invert ： 上記の有効・無効を反転します。つまり、ローカルプレイヤーのビューポイントが Area にセットしたコライダーの範囲内だと無効/非アクティブに、範囲外だと有効/アクティブになります。  
- Include VRC Camera : チェックすると、VRCカメラとドローンの視点もカリングチェックの計算に含めます。  

### Boundary Culling

以下のパラメーターがあります。  

- Renderers ： ローカルプレイヤーのビューポイントが指定した境界面内にある間、ここにセットした `Renderer` 系コンポーネントが有効になります。逆に境界面外にある間は無効になります。  
- Game Objects ： ローカルプレイヤーのビューポイントが Area にセットしたコライダーの範囲内にある間、ここにセットしたゲームオブジェクトがアクティブになります。逆にコライダーの範囲外にある間は非アクティブになります。  
- Point ： 境界面の基準点となるオブジェクト。未設定の場合はこのオブジェクト自身の座標となります。  
- Normal ： Point オブジェクトを基準に境界面を指定します。例えば(0, 1, 0)にすると、Y軸が垂線となる平面すなわちXZ平面を境界面になり、Y+側が外側となります。  
- Include VRC Camera : チェックすると、VRCカメラとドローンの視点もカリングチェックの計算に含めます。  

### Canvas Distance Fade

以下のパラメーターがあります。  

- Canvas Groups ： ここにセットした `Canvas Group` の Aplha値と Interactable が操作されます。  
- Fade Start ： この距離よりプレイヤーのビューポイントが近い時 Aplha = 1 になります。  
- Fade End ： この距離よりプレイヤーのビューポイントが遠い時 Aplha = 0 になり、Interactable が無効になります。
- Inactive When Fadeout : 有効にすると、Fade End よりプレイヤーのビューポイントが遠い時に非アクティブにもなります。この機能を使う場合、このコンポーネントが非アクティブにならないように別オブジェクトに分けてください。

Fade Start ～ Fade End 間にプレイヤーのビューポイントがある間は、距離の割合に応じて Aplha 値が線形比例します。  
値が Fade Start > Fade End で設定されていると遠近の処理が反転します。  

### Impact Effect by Player

以下のパラメーターがあります。

- Effect Prefab ： ここにセットしたプレハブが複製、プールされ、必要に応じてアクティブになります。セットするプレハブは Hierarchy 上に無くてもOKです。
- Impact Speed ： プレイヤーがこの速度以上で接触した時に **Effect Prefab** をアクティブにします。
- High Effect Prefab ： ここにセットしたプレハブが複製、プールされ、必要に応じてアクティブになります。セットするプレハブは Hierarchy 上に無くてもOKです。
- High Impact Speed ： プレイヤーがこの速度以上で接触した時に、**Effect Prefab** の代わりに **High Effect Prefab** をアクティブにします。
- Pool Size ： プレハブを Instantiate(複製)する個数。この数まで同時にアクティブ化可能になります。ワールド読み込みの負荷が高い場合は値を下げてください。最大32。
- Normal ： 衝突を受け付ける”法面”を規定します。(0, 0, 0)以外に設定すると、反対方向からの衝突を無視するようになります。ローカル座標系です。デフォルトは(0, 1, 0)、つまりこのコライダーに上から衝突した時だけ反応します。
- Effect Time ： アクティブになったプレハブは、この時間が経過後に非アクティブに戻ります。単位：秒

### ViewPoint Tracker (Obsolete)

ローカルプレイヤーのビューポイント座標が更新される度にその座標を渡してくれる一元管理ギミックです。  
*View Point Receiver* 配列には `IViewPointReceiver` を継承したU#コンポーネントをセットすることができ、下記メソッドに、ローカルプレイヤーのビューポイント座標を毎フレーム送信します。  

```csharp
public override void ReceiveViewPoint(Vector3 position, Quaternion rotation) { }
```

publicな *viewPointPosition* 変数(Vector3型)を持つ *UdonBehaviour* コンポーネントを *Position Receiver* 配列にセットすると、ビューポイント座標に変化があったフレーム毎に、その変数にビューポイント座標を書き込みます。  
同様に、public な *viewPointRotation* 変数(Quaternion)を持つ *UdonBehaviour* コンポーネントを *Rotation Receiver* 配列にセットすると、ビューポイントの向きに変化があったフレーム毎に、その変数にビューポイント回転を書き込みます。  
