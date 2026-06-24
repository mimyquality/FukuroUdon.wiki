# 概要

一言で言うとジェネリック DO Tween Pro です。  
オブジェクトにアタッチすることで、そのオブジェクトがアクティブになった際に遷移アニメーション加える事ができます。遷移アニメーションとは、オブジェクトの位置やスケールを徐々に変えたり、フェード処理をしたり、音量意やピッチを徐々に変えたり…といった動作です。  
アタッチしたオブジェクトとは別のオブジェクトを操作対象に指定もできるほか、オブジェクトのアクティブに連動させずに UI のボタンなどから再生・中断・再開処理を指示するようにもできます。  
コールバックイベントにより、上手く組み合わせれば「一つめの遷移アニメーションが終わったら次の遷移アニメーションを再生する」といった動かし方も可能です。  

## 導入手順

[[導入手順|Installation]]

## パッケージ内容

- **DON Tween** ファミリー : 対象に指定したオブジェクト(の所定のコンポーネント)に対して、選んだコンポーネントに応じた遷移アニメーションが再生されます。
- **DON Tween Delayed** ファミリー : 対象に指定したオブジェクトに対して、指定の秒数後にオンオフ(例えばアクティブ状態など)を切り替えます。
- **DON Tween Path** : いくつかのオブジェクトを組み合わせて道を作り、それに沿って対象に指定したオブジェクトを移動させます。

## 使い方

DON Tween を付けたいオブジェクトを Hierarchy から選択し、「Add Comppnent」から `DONTween` と検索して、使いたいコンポーネントを選んでアタッチしてください。  

![dontweenaddcomponent](https://github.com/user-attachments/assets/77298909-babd-401a-bf33-6ae0b380556e)

### DON Tween 共通事項

DON Tween は遷移アニメーションを司るコンポーネントのため、(Animator Controller の Transition めいた)設定項目を Tween Settings 項として共通で持っています。この設定値で、どう動かすかを設定します。  
そして Value Settings 項として、コンポーネントの種類ごとにアニメーションの狙い値を持っています。  
ランタイム上で設定値を変更する場合、設定変更後に `Reconfigure()` を実行して反映する必要があります。  

- Target : 操作対象のオブジェクト。空ならこのコンポーネントが付いたオブジェクト自身を操作対象にします。
- Fixed Duration : Duration の扱い方。チェックすると単純な遷移時間(秒)として扱います。チェックを外すと移動速度、つまり unit / Duration(秒) として扱います。
- Duration : 遷移にかける時間。単位[秒]
- Delay : 遷移アニメーションの開始を遅らせる時間。単位[秒]
- Ease Type : 遷移アニメーションの挙動。None を選ぶと Custom Ease の挙動になります。
- Custom Ease : Animation Curve で遷移アニメーションの挙動を指定します。Ease Type が None の時に採用されます。
- Loops : 遷移アニメーションのループ回数。-1 を指定すると無限ループします。
- Loop Type : ループ再生時の挙動。
  - Restart : 最初から再生を再開します。
  - Yoyo : 順再生と逆再生を繰り返します。
  - Incremental : 各ループの値を前回の終了値に加算します。
- Tween Direction : 再生方向。
  - To : 現在の値から再生開始され、狙い値に向かって遷移します。
  - From : 狙い値から再生開始され、現在の値に向かって遷移します。あくまで順再生である事に注意してください。これは、オブジェクトが配置された位置に「出現」するアニメーションに便利です。
- Play On Awake : このオブジェクトがアクティブになった際に、自動的に遷移アニメーションを再生します。仕様上 Target に別オブジェクトを指定していても、このオブジェクトのアクティブ化がトリガーとなります。
- Callback : Tween アニメーション実行後の各イベントを受け取る Uon スクリプト。空なら何もしません。
- Callback Name On Complete : 遷移アニメーションの再生完了時に、Callback にセットした Udon スクリプトに対して、この名前のメソッドを実行します。

> [!TIP]
> Ease Type (イージングの種類)とその動きのイメージ。  
> <https://easings.net/>  

以下のメソッドを持ちます。UI から制御したり、コールバックイベントとして呼び出すことが出来ます。  

| 返り値 | 名前 | 説明 |
| ----- | ---- | ---- |
| void | Reconfigure() | このコンポーネントの設定値の変更を反映します。再生中の遷移アニメーションは停止します。 |
| void | Play() | 遷移アニメーションを一時停止していたところから再開します。 |
| void | Pause() | 遷移アニメーションを一時停止します。 |
| void | Complete() | 遷移アニメーヨンをいきなり完了させます。 |
| void | Restart() | 遷移アニメーションを最初から再生します。 |
| void | Flip() | 再生方向(順再生⇔逆再生)を反転します。遷移アニメーションの再生状態は変えません。 |
| void | PlayBackwards() | 再生方向を順再生にして遷移アニメーションを再生します。 |
| void | PlayForwards() | 再生方向を逆再生にして遷移アニメーションを再生します。 |

Udon の制限により、Udon スクリプトに対して UI のクリックイベント等からは `SendCustomEvent(string eventName)` としてメソッドを実行させる必要があります。  

![UIEventToUdon](https://github.com/user-attachments/assets/91754faa-ce29-4381-b6f3-8fc29abbb606)

### DON Tween Transform

対象オブジェクトの Transform のプロパティ(Position, Rotation, Scale)に対して遷移アニメーションします。  

- Change Property : Transform のどの項目を遷移アニメーションさせるか。
- Position : 位置の狙い値。
- Rotation : 回転の狙い値。
- Scale : スケールの狙い値。
- Relative To : 狙い値の扱い。スケールは Unity の制約により、この設定に依らずローカル空間として扱われます。
  - Self : ローカル空間として扱います。
  - World : ワールド空間として扱います。
- Update Mode : 遷移アニメーションの適用タイミングです。
  - Update : ループの最初の方で実行されます。
  - LateUpdate : Update や Animator の処理の後で実行されます。
  - FixedUpdate : 他の Update 系とは独立した周期で実行されます。物理演算用。
  - PostLateUpdate : LateUpdate 処理の後で実行されます。カメラ、IK、またはその他の LateUpdate 処理の挙動をオーバーライドする場合に便利です。
- Reference Transform : 上記の値を無視して、ここにセットした Transform のプロパティ値を狙い値として参照します。Relative To の影響を受けます。

Update 実行時。
 VRCTweenUpdateType.LateUpdate (1): LateUpdate 実行時。
  VRCTweenUpdateType.FixedUpdate (2): FixedUpdate 実行時。
   VRCTweenUpdateType.PostLateUpdate (3): 

### DON Tween UI Rect

対象オブジェクトの Rect Transform のプロパティ(Pos X, Pos Y, Width, Height)に対して遷移アニメーションします。  

- Change Property : Rect Transform のどの項目を遷移アニメーションさせるか。
- Anchor Pos : Pos X と Pos Y の狙い値。
- Size Delta : Width と Height の狙い値。
- Reference Transform : 上記の値を無視して、ここにセットした Rect Transform のプロパティ値を狙い値として参照します。

### DON Tween UI Graphic

対象オブジェクトの UI 系コンポーネント(主に Image)の Color プロパティ(RGB, A)に対して遷移アニメーションします。  
Fade は Canvas Group に対しても有効です。  

- Change Property : Color のどの項目を遷移アニメーションさせるか。
- Color : RGB チャンネルの狙い値。
- Fade : A チャンネルの狙い値。

### DON Tween UI Slider

対象オブジェクトの Slider コンポーネントの Value に対して遷移アニメーションします。  

- Tween Value : Value の狙い値。
- Reference Slider : 上記の値を無視して、ここにセットした Slider の Value 値を狙い値として参照します。

### DON Tween Renderer

対象オブジェクトの Renderer 系コンポーネントのマテリアルプロパティに対して遷移アニメーションします。  
Material Property Block を使用しているため、GPU Instancing にも対応しています。  

- Change Property : どの項目を遷移アニメーションさせるか。
- Color Name : Color 型のシェーダープロパティ名。
- Color : Color 型の狙い値。
- Float Name : Float 型(Range 型も含む)のシェーダープロパティ名。
- Float Value : Float 型の狙い値。

> [!TIP]
> シェーダーによって採用しているシェーダープロパティ名は異なります。マテリアルインスペクターで変更したいシェーダープロパティ名を確認してください。  
> 一般的なプロパティ名は、メインカラーの `_Color`, 発光の `_EmissionColor`, `_Metallic`, `_Glossiness`, `_Cutoff` などです。  
> ![ShaderPropertyList](https://github.com/user-attachments/assets/2e47ad84-93c6-4efb-b5e5-8a4cb8d93fbe)  

### DON Tween Sprite

対象オブジェクトの Sprite Renderer の Color プロパティ(RGB, A)に対して遷移アニメーションします。  

- Change Property : Color のどの項目を遷移アニメーションさせるか。
- Color : RGB チャンネルの狙い値。
- Fade : A チャンネルの狙い値。

### DON Tween Light

対象オブジェクトの Light コンポーネントのプロパティに対して遷移アニメーションします。  

- Change Property : どの項目を遷移アニメーションさせるか。
- Intensity : Intensity の狙い値。
- Color : RGB チャンネルの狙い値。

### DON Tween Audio

対象オブジェクトの Audio Source コンポーネントのプロパティに対して遷移アニメーションします。  

- Change Property : どの項目を遷移アニメーションさせるか。
- Volume : 音量の狙い値。
- Pitch : ピッチの狙い値。

### DON Tween Delayed Active

対象オブジェクトのアクティブ状態を一定時間経過後に狙い値に切り替えます。  
特性上中間状態というものが存在しないため、幾つかのパラメーターは設定しても無意味です。  

- Object Active : オブジェクトのアクティブ状態の狙い値。

### DON Tween Path

道標(ウェイポイント)としてオブジェクトの配列を設定しておき、対象オブジェクトを一連の道標に沿って移動させます。  
対象オブジェクトの初期位置がスタート地点として含まれる事に注意してください。  

- Waypoints : この配列にセットしたオブジェクトの順に、その位置に向かって順々に移動していきます。
- Path Type : Waypoints オブジェクト間の道筋の補間方法。
  - Linear : Waypoints オブジェクト同士を直線で結んだ道筋にします。
  - Catmull Rom : オブジェクトを通るようにしつつ滑らかに結んだ道筋にします。
- Path Resolution : Path Type が Catmull Rom の時の滑らかさ。
- Close Path : チェックすると Waypoints 配列の最後とスタート地点を繋ぎ、ループ形状にします。
- Relative To : 対象オブジェクトと Waypoints の座標の扱い。
  - Self : ローカル空間として扱います。
  - World : ワールド空間として扱います。
- Update Mode : 遷移アニメーションの適用タイミングです。
  - Update : ループの最初の方で実行されます。
  - LateUpdate : Update や Animator の処理の後で実行されます。
  - FixedUpdate : 他の Update 系とは独立した周期で実行されます。物理演算用。
  - PostLateUpdate : LateUpdate 処理の後で実行されます。カメラ、IK、またはその他の LateUpdate 処理の挙動をオーバーライドする場合に便利です。
