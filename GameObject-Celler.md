# 概要

VRChatのワールドに置いて、多量のオブジェクトのアクティブを管理するギミックです。  
主に店舗系ワールドのグラスや料理等、ピックアップオブジェクトの出し入れに使う想定です。

有り体に言うと、 `VRC Object Pool` を操作する U# スクリプトセットです。

## 導入手順

[[導入手順|Installation]]

## パッケージ内容

- `VRC Object Pool` を Udon から操作しやすくするマネージャーコンポーネント
- ObjectPool に登録したオブジェクトを操作するスイッチ
- ObjectPool に登録したオブジェクトが触れると消せるコライダー (ゴミ箱的に使えます)

## 使い方

*Packages > Fukuro Udon > Samples > GameObjectCeller* フォルダー内にサンプル Prefab が入っています。プレハブを Hierarchy に置いてください。  
**ObjectPool** オブジェクトの `VRC Object Pool` コンポーネントにある *Pool* 配列に、管理したいオブジェクトを登録することでギミックの対象になります。  
サンプル Prefab には動作確認用 Pickup オブジェクトが *Pool* にセット済みです。不要であれば削除してください。  

![image](https://github.com/user-attachments/assets/2c1a56ef-a0ab-451a-b00d-b16d17040e2a)

同期のため、**ObjectPool** オブジェクト自体は常にアクティブでいるようにしてください。  
*Pool* 配列に登録されているオブジェクトが管理対象となるため、必ずしも **ObjectPool** オブジェクトの子オブジェクトにする必要はありません。  
*Pool* 配列に登録したオブジェクトはワールド読み込み時に自動で非アクティブになるため、Hierarchy 上で非表示にしておく必要はありません。また、アクティブ状態は同期しますが、位置同期はしないため、必要に応じて登録オブジェクトに `VRC Object Sync` コンポーネントを追加してください。拙作 [[Manual ObjectSync|Manual-ObjectSync]] を `VRC Object Sync` の代わりに使う事も可能です。  
位置同期の関係で上手く位置リセットされない場合は [[ActiveRelay with Return|Active-Relay#activerelay-with-return]] の併用をお試しください。  

> [!TIP]
> ギミックによっては Prefab の構造上、同期用オブジェクトを親オブジェクトとして、実際に動くオブジェクト(ピックアップオブジェクト等)を子にしているものがあります。そういったギミックをスポーンさせたい場合は、子の動くオブジェクトの方を *Pool* 配列にセットしてください。  
> 親の方をセットした場合、そのギミックの同期が壊れたり、リターンさせても位置がリセットされないなど正常に動きません。  

それぞれのスイッチは、子にある仮メッシュオブジェクトを消して好きな見た目のスイッチに差し替え、コライダーサイズを調整してお使いください。  

### SpawnSwitch & ReturnAllSwitch

とりあえず一番よく使いそうなスイッチをサンプルプレハブに含めてあります。  

- **SpawnSwitch** は Target に設定した ObjectPool からオブジェクトを1つスポーンさせます。  
- **ReturnAllSwitch** は Target に設定した ObjectPool の Pool 配列内オブジェクトを全てリターン(非アクティブに)します。  

スイッチの *Switch Type* を切り替える事で、スイッチが実行する機能を変える事ができます。

### Dust Box

Target に設定した ObjectPool の *Pool* 配列に登録されているオブジェクトがこのコライダーと接触すると、接触したオブジェクトがリターンします。  

> [!IMPORTANT]
> Dust Box と接触するには、Pool 配列に登録されたオブジェクトにコライダーが付いていて、Dust Box のコライダーと衝突(Trigger)イベントを起こす関係になっている必要があります。標準では、Dust Box には *isTrigger* オンのコライダーのみが付いています。  
> Trigger イベントの詳細は Unity マニュアルの[衝突の基本](https://docs.unity3d.com/ja/2022.3/Manual/CollidersOverview.html)を参照してください。  

### Dust Box Return Trigger

ObjectPool の *Pool* 配列に登録されたオブジェクトが Dust Box と直接接触させられない時用の補助コンポーネントです。  
このオブジェクトが Dust Box と接触した時に、*Return Target* に指定したオブジェクトがリターンします。*Return Target* には *Pool* 配列内のオブジェクトを指定してください。  

## 高度な使い方

### ObjectPool Manager

`VRC Object Pool` を前提としたスクリプトです。  
`VRC Object Pool` のエイリアスとなるメソッド・プロパティを含む、以下の追加メソッドとプロパティが扱えます。

| 返り値       | 名前               | 説明                                                                                                                    |
| ------------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| GameObject[] | Pool               | `VRCObjectPool.Pool` のエイリアスです                                                                                   |
| Vector3[]    | StartPositions     | `VRCObjectPool.Pool` の各オブジェクトの初期位置                                                                          |
| Quaternion[] | StartRotations     | `VRCObjectPool.Pool` の各オブジェクトの初期回転                                                                          |
| GameObject   | LastSpawnedObject  | 最後にスポーンしたオブジェクト。一度も TryToSpawn に成功していない場合はnull                                                |
| int          | CountAll           | 有効なプールオブジェクトの総数                                                                                            |
| int          | CountActive        | アクティブになっているオブジェクトの数                                                                                    |
| int          | CountInactive      | 非アクティブになっているオブジェクトの数                                                                                  |
| void         | Shuffle()          | `VRCObjectPool.Shuffle()` のエイリアスです                                                                              |
| GameObject   | TryToSpawn()       | `VRCObjectPool.TryToSpawn()` のエイリアスです。返り値：スポーンに成功した時はその GameObject、それ以外は null               |
| GameObject[] | SpawnAll()         | プール内の全てのオブジェクトが出るまで TryToSpawn します。返り値：スポーンに成功した GameObject が含まれた GameObject[] 配列  |
| void         | Return(GameObject) | `VRCObjectPool.Return(GameObject)` のエイリアスです                                                                     |
| void         | Return()           | プールの要素番号が最も若いアクティブオブジェクトを Return します                                                            |
| void         | Return(int)        | Return するオブジェクトをプールの要素番号で指定して Return します                                                          |
| void         | ReturnAll()        | 全てのプールオブジェクトを Return します                                                                                  |
| void         | CallShuffle()      | `SendCustomNetworkEvent()` から呼び出す用の `Shuffle()` です                                                             |
| void         | CallTryToSpawn()   | `SendCustomNetworkEvent()` から呼び出す用の `TryToSpawn()` です                                                          |
| void         | CallSpawnAll()     | `SendCustomNetworkEvent()` から呼び出す用の `SpawnAll()` です                                                            |
| void         | CallReturnFirst()  | `SendCustomNetworkEvent()` から呼び出す用の `Return()` です                                                              |
| void         | CallReturn(int)    | `SendCustomNetworkEvent()` から呼び出す用の `Return(int)` です                                                           |
| void         | CallReturnAll()    | `SendCustomNetworkEvent()` から呼び出す用の `ReturnAll()` です                                                           |

### ObjectPool Controller

`ObjectPool Manager` のスポーン・リターン操作をするためのスイッチ用スクリプトです。  
同じオブジェクトにコライダーを付けるとインタラクトできるように鳴ります。  

- Target ： 操作対象の `ObjectPool Manager` です
- Switch Type ： このオブジェクトをインタラクトした時の挙動です
  - Spawn ： *Tatget* のオーナーに CallTryToSpawn() を実行させます
  - RandomSpawn ： *Tatget* のオーナーに CallShuffle() と CallTryToSpawn() を実行させます
  - SpawnAll ： *Tatget* のオーナーに CallSpawnAll() を実行させます
  - ReturnFirst ： *Tatget* のオーナーに CallReturnFirst() を実行させます　※引数無し
  - ReturnAll ： *Tatget* のオーナーに CallReturnAll() を実行させます

以下の public メソッドがあります。  

| 返り値 | 名前       | 説明                                       |
| ------ | --------- | ------------------------------------------ |
| void   | Execute() | 実行するとインタラクトと同じ処理を実行します。 |

## サンプル

以下のワールドにサンプルを設置しています。  
<https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b>
