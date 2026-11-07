# 概要

VRChatのワールドに設置できるドアギミックです。取手を掴んで開閉操作させる事ができます。開閉状態は同期します。  
スライドドアとスイングドアの2種用意しております。  
また、[[連携コンポーネント|Active-Relay#activerelay-by-limited-constraint]]を追加することで、全開/全閉になった時に指定したオブジェクトのアクティブ状態を操作できます。  

> [!IMPORTANT]
> モデルは別途ご用意ください。  

## 導入手順

[[導入手順|Installation]]

## パッケージ内容

- スライドドアギミックとそのサンプル
- スイングドアギミックとそのサンプル

## 使い方

*Packages > Fukuro Udon > Samples > GrabbableDoor* にサンプルプレハブが入っています。  
サンプルプレハブを Hierarchy に置いたら1回 Unpack して、 **MoveDoor** の中にある仮メッシュオブジェクト(**MoveModel**)を消して、ご自身のドアのモデルに差し替えてください。  
**StaticModel** オブジェクトは子にドア枠などを入れる想定ですが、不要であれば丸ごと削除して大丈夫です。  

![image](https://github.com/mimyquality/FukuroUdon/assets/86596687/68ba9bc7-8dd4-473f-a2a6-4bde05569889)

**PickupHandle** の子にはメッシュオブジェクトは入れずに、コライダーだけ取っ手にしたい位置・サイズに調整してください。位置は Transform で、大きさは Collider の Size で調整することをお勧めします。  
ドアの開閉状態を同期させたくない場合は、このオブジェクトに付いている `VRC Object Sync` を Remove (削除)してください。  

スライドドアは **MoveDoor** オブジェクトに付いている `Limited Position Constraint` コンポーネントの、スイングドアは `Limited Twist Constraint` コンポーネントの各 Limit Settings パラメーターを調整する事で可動範囲を制限できます。  
なお、スイングドアの回転中心は **MoveDoor** オブジェクトです。  

## 高度な使い方

このギミックは、手を離す(Drop する)と所定の位置に戻ってくる不可視ピックアップオブジェクト(**PickupHandle**)と、このピックアップオブジェクトに制限付きで追従する Limited Constraint を組み合わせる事で、掴めるドアギミックを実現しています。  
Limited Constraint ファミリーはこのギミックで使用しているものの他にもいくつか用意があり、それぞれを単体の範囲制限付きコンストレイントのように使う事もできます。  
なお制限をかける関係もあり、設定を簡素にするためコンストレイントとしては元の Unity や VRC Constraint の一部設定を省略していたり、挙動が異なる部分があります。  

### Pickup Handle

このコンポーネントは [[Fix Pickup Up|Fix-Pickup-Up#pickup-hundle]] に移りました。  

### Limited Position Constraint

オブジェクトの"位置"を操作します。  
追従対象との最初の相対位置を考慮します。Unity Constraint 風に言うと [Activate] ボタンで設定したような挙動になります。  

以下のパラメーターがあります。  

**コンストレイント設定**  

- Target Transform : 操作対象のオブジェクト。無指定の場合はこのコンポーネントを付けたオブジェクト自身を操作します。
- Source Transform : 追従対象のオブジェクト。
- Weight : どれくらい追跡対象に追従するか。
- Smoothing Factor : 0以上にすると、追従対象に少し遅れて接近するようになります。
- Solve In Local Space : 有効にすると、ローカル空間 to ローカル空間で追従計算します。

**制限設定**  

- Min Position : 各軸の下限値
- Max Position : 各軸の上限値
- Relative To : 制限軸の基準にする空間を選択します。
  - World : ワールド空間
  - Self : 操作対象オブジェクトのローカル空間

**制限イベント**  

このコンポーネントと同じオブジェクトに以下のパブリックメソッドを持つ U# または publc なカスタムイベントを持つ Udon Graph をアタッチすると、その制限端に達した時・制限端から離れた時に呼び出されます。

| スコープ | 返り値 | 名前             | 説明                                  |
|----------|--------|------------------|---------------------------------------|
| public   | void   | OnReachedMinX()  | X軸の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinX() | X軸の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxX()  | X軸の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxX() | X軸の上限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMinY()  | Y軸の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinY() | Y軸の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxY()  | Y軸の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxY() | Y軸の上限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMinZ()  | Z軸の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinZ() | Z軸の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxZ()  | Z軸の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxZ() | Z軸の上限端から離れた時に呼ばれます。 |

### Limited Rotation Constraint

オブジェクトの"回転"を操作します。  
最初の追従対象との相対回転を考慮します。Unity Constraint 風に言うと [Activate] ボタンで設定したような挙動になります。  

以下のパラメーターがあります。

**コンストレイント設定**

- Target Transform : 操作対象のオブジェクト。無指定の場合はこのコンポーネントを付けたオブジェクト自身を操作します。
- Source Transform : 追従対象のオブジェクト。
- Weight : どれくらい追跡対象に追従するか。
- Smoothing Factor : 0以上にすると、追従対象に少し遅れて接近するようになります。
- Solve In Local Space : 有効にすると、ローカル空間 to ローカル空間で追従計算します。

**制限設定**

- Limit Type : 回転を制限する方法。
  - Rotate : 元の回転から追従対象へ最短経路で回した時の回転角度。(ロール回転も評価に含まれます)
  - Euler Angles : 元の回転から追従対象へオイラー角で回した時の各軸ごとの回転角度。
- Max Angle : 回転角度の制限値。 Rotate でのみ機能します。
- X Axis Range : X軸のオイラー角回転の下限値と上限値。Euler Angles でのみ機能します。
- Y Axis Range : Y軸のオイラー角回転の下限値と上限値。Euler Angles でのみ機能します。
- Z Axis Range : Z軸のオイラー角回転の下限値と上限値。Euler Angles でのみ機能します。
- Relative To : 制限軸の基準にする空間を選択します。
    - World : ワールド空間
    - Self : 操作対象オブジェクトのローカル空間

**制限イベント**  

このコンポーネントと同じオブジェクトに以下のパブリックメソッドを持つ U# または publc なカスタムイベントを持つ Udon Graph をアタッチすると、その制限端に達した時・制限端から離れた時に呼び出されます。

| スコープ | 返り値 | 名前                 | 説明                                       |
|----------|--------|----------------------|--------------------------------------------|
| public   | void   | OnReachedMaxAngle()  | 制限角度の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxAngle() | 制限角度の上限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMinX()      | X軸回転の下限端に達した時に呼ばれます。    |
| public   | void   | OnDepartedMinX()     | X軸回転の下限端から離れた時に呼ばれます。  |
| public   | void   | OnReachedMaxX()      | X軸回転の上限端に達した時に呼ばれます。    |
| public   | void   | OnDepartedMaxX()     | X軸回転の上限端から離れた時に呼ばれます。  |
| public   | void   | OnReachedMinY()      | Y軸回転の下限端に達した時に呼ばれます。    |
| public   | void   | OnDepartedMinY()     | Y軸回転の下限端から離れた時に呼ばれます。  |
| public   | void   | OnReachedMaxY()      | Y軸回転の上限端に達した時に呼ばれます。    |
| public   | void   | OnDepartedMaxY()     | Y軸回転の上限端から離れた時に呼ばれます。  |
| public   | void   | OnReachedMinZ()      | Z軸回転の下限端に達した時に呼ばれます。    |
| public   | void   | OnDepartedMinZ()     | Z軸回転の下限端から離れた時に呼ばれます。  |
| public   | void   | OnReachedMaxZ()      | Z軸回転の上限端に達した時に呼ばれます。    |
| public   | void   | OnDepartedMaxZ()     | Z軸回転の上限端から離れた時に呼ばれます。  |

### Limited Scale Constraint

オブジェクトの"スケール"を操作します。Unity の制限に基づき、ローカル空間 to ローカル空間での追従となります。  
他のコンポーネントと異なり、追従対象との相対値は考慮されません。Unity Constraint 風に言うと、[Zero] ボタンで設定したような挙動になります。  

以下のパラメーターがあります。

**コンストレイント設定**

- Target Transform : 操作対象のオブジェクト。無指定の場合はこのコンポーネントを付けたオブジェクト自身を操作します。
- Source Transform : 追従対象のオブジェクト。
- Weight : どれくらい追跡対象に追従するか。
- Smoothing Factor : 0以上にすると、追従対象に少し遅れて接近するようになります。

**制限設定**

- Min Scale : 各軸の下限値
- Max Scale : 各軸の上限値

**制限イベント**  

このコンポーネントと同じオブジェクトに以下のパブリックメソッドを持つ U# または publc なカスタムイベントを持つ Udon Graph をアタッチすると、その制限端に達した時・制限端から離れた時に呼び出されます。

| スコープ | 返り値 | 名前             | 説明                                  |
|----------|--------|------------------|---------------------------------------|
| public   | void   | OnReachedMinX()  | X軸の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinX() | X軸の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxX()  | X軸の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxX() | X軸の上限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMinY()  | Y軸の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinY() | Y軸の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxY()  | Y軸の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxY() | Y軸の上限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMinZ()  | Z軸の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinZ() | Z軸の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxZ()  | Z軸の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxZ() | Z軸の上限端から離れた時に呼ばれます。 |

### Limited Aim Constraint

オブジェクトの"回転"を"向き"として操作します。  
最初の追従対象との相対位置を考慮します。Unity Constraint 風に言うと、Aim Vector が最初から追従対象に向いているものとして設定されます。  
角度制限の都合上、Unity や VRChat の Aim Constraint と異なり、Up 軸に Weight の重みは乗りません。  

以下のパラメーターがあります。

**コンストレイント設定**

- Target Transform : 操作対象のオブジェクト。無指定の場合はこのコンポーネントを付けたオブジェクト自身を操作します。
- Source Transform : 追従対象のオブジェクト。
- Weight : どれくらい追跡対象に追従するか。
- Smoothing Factor : 0以上にすると、追従対象に少し遅れて接近するようになります。
- Source Aim Type : 追従対象にどのように向きを追従するか。
  - Object Aim : 追従対象の"位置"に向くよう追従します。Unity Constraint を普通に設定したのと同じです。
  - Object Rotation Aim : 追従対象の Source Aim Vector 軸に揃うよう追従します。言い換えると、追従対象の"回転"に追従します。
- Source Aim Vector : 追従対象の追従基準とする軸。 Object Rotation Aim でのみ機能します。

- Up Vector : Up 軸とする操作対象の軸方向。なるべく追従対象に対して直角になる向きを指定してください。
- World Up Type : Up 軸の追従方法。
  - Scene Up : ワールド空間上の Y+ 方向つまり真上を向くようロール回転します。
  - Object Up : World Up Object で指定したオブジェクトの"位置"に向くようロール回転します。
  - Object Rotation Up : World Up Object で指定したオブジェクトの World Up Vector 軸に Up 軸が揃うようロール回転します。
  - Vector : ワールド空間上の World Up Vector 方向を向くようロール回転します。
  - None : Up 軸を操作しません。実際にはロール回転方向が不定となります。
- World Up Vector : Up 軸を揃える対象軸。Object Rotation Up と Vector でのみ機能します。
- World Up Object : Up 軸の追従先となるオブジェクト。 Object Up と Object Rotation Up でのみ機能します。

**制限設定**

- Limit Type : 回転を制限する方法。
  - Angle : 元の回転から追従対象へ最短経路で回した時の回転角度。(ロール回転は評価に含みません)
  - Polar : Up 軸方向を"上"としたとき、元の回転から追従対象へ最短経路で回した時の上下と左右それぞれの回転角度。
- Max Angle : 回転角度の制限値。 Angle でのみ機能します。
- Yaw Range : いわゆる左右の回転角度の下限値と上限値。Polar でのみ機能します。
- Pitch Range : いわゆる上下の回転角度の下限値と上限値。Polar でのみ機能します。

**制限イベント**  

このコンポーネントと同じオブジェクトに以下のパブリックメソッドを持つ U# または publc なカスタムイベントを持つ Udon Graph をアタッチすると、その制限端に達した時・制限端から離れた時に呼び出されます。

| スコープ | 返り値 | 名前                 | 説明                                       |
|----------|--------|----------------------|--------------------------------------------|
| public   | void   | OnReachedMaxAngle()  | 制限角度の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxAngle() | 制限角度の上限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMinYaw()    | 左右回転の左端に達した時に呼ばれます。     |
| public   | void   | OnDepartedMinYaw()   | 左右回転の左端から離れた時に呼ばれます。   |
| public   | void   | OnReachedMaxYaw()    | 左右回転の右端に達した時に呼ばれます。     |
| public   | void   | OnDepartedMaxYaw()   | 左右回転の右端から離れた時に呼ばれます。   |
| public   | void   | OnReachedMinPitch()  | 上下回転の上端に達した時に呼ばれます。     |
| public   | void   | OnDepartedMinPitch() | 上下回転の上端から離れた時に呼ばれます。   |
| public   | void   | OnReachedMaxPitch()  | 上下回転の下端に達した時に呼ばれます。     |
| public   | void   | OnDepartedMaxPitch() | 上下回転の下端から離れた時に呼ばれます。   |

### Limited Twist Constraint

オブジェクトの"回転"を"向き"として軸固定で操作します。  
Limited Aim Constraint で同じ事をしようとすると複雑過ぎるために用意されました。Physbone を Hinge で設定したような挙動になります。  
最初の追従対象との相対位置を考慮します。Unity Constraint 風に言うと、Up Vector が最初から追従対象に向いているものとして設定されます。  

以下のパラメーターがあります。  

**コンストレイント設定**

- Target Transform : 操作対象のオブジェクト。無指定の場合はこのコンポーネントを付けたオブジェクト自身を操作します。
- Source Transform : 追従対象のオブジェクト。
- Weight : どれくらい追跡対象に追従するか。
- Smoothing Factor : 0以上にすると、追従対象に少し遅れて接近するようになります。
- Twist Axis : 回転の基準とする軸。
- Source Aim Type : 追従対象にどのように向きを追従するか。
  - Object Aim : 追従対象の"位置"に向くよう追従します。Unity Constraint を普通に設定したのと同じです。
  - Object Rotation Aim : 追従対象の Source Aim Vector 軸に揃うよう追従します。言い換えると、追従対象の"回転"に追従します。
- Source Aim Vector : 追従対象の追従基準とする軸。 Object Rotation Aim でのみ機能します。

**制限設定**

- Angle Range : 回転角度の下限値と上限値。

**制限イベント**  

このコンポーネントと同じオブジェクトに以下のパブリックメソッドを持つ U# または publc なカスタムイベントを持つ Udon Graph をアタッチすると、その制限端に達した時・制限端から離れた時に呼び出されます。

| スコープ | 返り値 | 名前                 | 説明                                       |
|----------|--------|----------------------|--------------------------------------------|
| public   | void   | OnReachedMinAngle()  | 制限角度の下限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMinAngle() | 制限角度の下限端から離れた時に呼ばれます。 |
| public   | void   | OnReachedMaxAngle()  | 制限角度の上限端に達した時に呼ばれます。   |
| public   | void   | OnDepartedMaxAngle() | 制限角度の上限端から離れた時に呼ばれます。 |

### ActiveRelay by Limited Constraint

Limited Constraint によってオブジェクトが制限端に達した時に、指定したオブジェクトのアクティブ状態を連動させるコンポーネントです。  
詳しくは [[ActiveRelay のページ|Active-Relay#activerelay-by-limited-constraint]] をご確認ください。  

## サンプル

以下のワールドにサンプルを設置しています。  
<https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b>
