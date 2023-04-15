## 概要

VRChatのワールドに設置して、インスタンス内の各プレイヤーの声量とアバター音量を統括管理し制御するためのギミックです。  
組み合わせにより、ミュート/シャウトエリア、メガホン、遠隔通話などの機能を同時に組み込むことができるようになります。  

## 使い方

*Samples/PlayerAudioMaster* フォルダーの中にある *PlayerAudioMaster_Sample* をHierarchyに置いてUnpackし、中の設定を書き換えたり、必要に応じて複製・削除して調整してください。  
![image](https://user-images.githubusercontent.com/86596687/231753249-50531452-493d-4353-a5fa-50211a191f69.png)

プレハブにないものは、新たにゲームオブジェクトを作り、Add Componentから Fukuro Udon > PlayerAudio Master と辿って欲しいコンポーネントをアタッチして設定してください。  
設定が終わったら、 `Player Audio Regulator系コンポーネント` が付いたオブジェクトを全て、 `Player Audio Supervisor` の `Player Audio Regulators` 配列にセットしてください。この配列での並び順が、複数にマッチする時の優先順になります。(上にある方が優先)  
配列の全ての条件にマッチしなかった場合は、 `Player Audio Supervisor` に設定したデフォルト値に書き戻されます。

プレイヤー声量とアバター音量の各設定値の詳細は[公式ドキュメント](https://docs.vrchat.com/docs/player-audio)を参照ください。

## 高度な使い方

### PlayerAudio Supervisor

このコンポーネントでインスタンス内の全てのプレイヤーを走査し、 `Player Audio Regulators` 配列の中から条件のマッチした `PlayerAudio Regulator` コンポーネントの設定値でプレイヤーの声量とアバター音量を上書きします。また、配列の全ての条件にマッチしなかった際に書き戻されるデフォルト値を設定します。  
負荷対策のため、プレイヤーの走査は1フレームにつき一人ずつ実行されます。そのためインスタンス人数が多かったりfpsが低下していると、条件マッチング処理の反応に1秒前後の遅延が出てきます。

- Player Audio Regulators :ここにセットした `PlayerAudio Regulator` 系コンポーネントがマッチング対象になります。同時に複数の条件にマッチした場合は、配列の上にあるものが優先されます。
- Default Voice Gain : デフォルトにするプレイヤー声量のゲイン(増幅値)
- Default Voice Distance Near : デフォルトにするプレイヤー声量の距離減衰開始距離 (単位meter)
- Default Voice Distance Far : デフォルトにするプレイヤー声量の発音限界距離 (単位meter)
- Default Voice Volumetric Radius : デフォルトにするプレイヤー声量の音源サイズ半径 (単位meter)　※基本的に0のままにしてください
- Default Voice Lowpass : デフォルトにするプレイヤー音声のローパスフィルター設定
- Default AvatarAudio Gain : デフォルトにするアバター音量のゲイン(増幅値)
- Default AvatarAudio Distance Near : デフォルトにするアバター音量の距離減衰開始距離 (単位meter)、アバターの設定値と小さい方が採用されます
- Default AvatarAudio Distance Far : デフォルトにするアバター音量の発音限界距離 (単位meter)、アバターの設定値と小さい方が採用されます
- Default AvatarAudio Volumetric Radius : デフォルトにするアバター音量の音源サイズ半径 (単位meter)、アバターの設定値と小さい方が採用されます
- Default AvatarAudio Force Spatial : デフォルトにするアバター音源のSpatialize設定、オフの場合アバターの設定値が採用されます
- Default AvatarAudio Custom Curve : デフォルトにするアバター音源の設定済みカスタムカーブを使うかどうかの設定、オフの場合アバターの設定値が採用されます

### PlayerAudio Regulator (共通項)

- Enable Channel Mode : チャンネル機能を有効にします
- Channel : チャンネル番号を指定します
- White List Player Name : この配列に登録された名前のプレイヤーのみが条件にマッチするようになります。配列Sizeが0ならこの機能は使われません
- Voice Gain : プレイヤー声量のゲイン(増幅値)
- Voice Distance Near : プレイヤー声量の距離減衰開始距離 (単位meter)
- Voice Distance Far : プレイヤー声量の発音限界距離 (単位meter)
- Voice Volumetric Radius : プレイヤー声量の音源サイズ半径 (単位meter)　※基本的に0のままにしてください
- Voice Lowpass : プレイヤー音声のローパスフィルター設定
- Avatar Audio Gain : アバター音量のゲイン(増幅値)
- Avatar Audio Distance Near : アバター音量の距離減衰開始距離 (単位meter)、アバターの設定値と小さい方が採用されます
- Avatar Audio Distance Far : アバター音量の発音限界距離 (単位meter)、アバターの設定値と小さい方が採用されます
- Avatar Audio Volumetric Radius : アバター音量の音源サイズ半径 (単位meter)、アバターの設定値と小さい方が採用されます
- Avatar Audio Force Spatial : アバター音源のSpatialize設定、オフの場合アバターの設定値が採用されます
- Avatar Audio Custom Curve : アバター音源の設定済みカスタムカーブを使うかどうかの設定、オフの場合アバターの設定値が採用されます

### PlayerAudio Regulator Area

このコンポーネントと一緒に付いたコライダーの範囲に居るプレイヤーとマッチするようになります。  
使えるコライダーの種類は `Box Collider`, `Sphere Collider`, `Capsule Collider`, **Convexにチェックを入れた** `Mesh Collider` の4つです。

範囲の指定にはコライダーを使用しますが、プレイヤー座標の判定基準はプレイヤーの原点(概ねアバターの足元)です。  
そのため、床に多少埋まってるくらいの範囲で指定すると丁度良くなります。  
![image](https://user-images.githubusercontent.com/86596687/232227012-264e4839-77c4-4e2c-9425-077c885a3e48.png)

### PlayerAudio Regulator Switch

このコンポーネントにはプレイヤーを一人だけ登録することができ、登録されたプレイヤーがマッチするようになります。  
このコンポーネントと一緒にコライダーも付けると、インタラクトしたプレイヤーを登録するスイッチになります。  
下記のメソッドを使って、他のU#スクリプトからプレイヤーを指定して登録する事もできます。(実行にはオーナー権が必要です)

- Switch Mode : このオブジェクトをインタラクトした時の挙動です
  - Toggle : インタラクトする度にこのコンポーネントにプレイヤーを登録⇔解除するかを切り替えます。既に誰かが登録済みの場合は登録できません
  - Button On : インタラクトしたプレイヤーをこのコンポーネントに登録します。既に誰かが登録済みの場合は上書き登録されます
  - Button Off : インタラクトしたプレイヤーをこのコンポーネントから解除します

| 返り値       | 名前               | 説明                                        |
| ------------ | ------------------ | ------------------------------------------ |
| void | AssignPlayer(VRCPlayerApi target) | 引数に指定したプレイヤーを登録します。 |
| void | ReleasePlayer() | このコンポーネントに登録されたプレイヤーを解除します。     |

### PlayerAudio Regulator List

このコンポーネントには複数のプレイヤーを登録することができ、登録されたプレイヤーがマッチするようになります。  
プレイヤーの登録には、別途連携するU#スクリプトから、オーナー権のある状態で以下メソッドを実行してください。  

| 返り値       | 名前               | 説明                                                                     |
| ------------ | ------------------ | ----------------------------------------------------------------------- |
| bool | AssignPlayer(VRCPlayerApi target) | 引数に指定したプレイヤーを登録します。返り値には登録の成否が入ります。 |
| void | ReleasePlayer(VRCPlayerApi target) | 引数に指定したプレイヤーを解除します。                              |
| void | ReleaseAllPlayer() | このコンポーネントから全プレイヤーの登録を解除します。                               |

### PARSwitchController

ピックアップオブジェクトから `PlayerAudio Regulator Switch` を操作できるようにする補助コンポーネントです。  
`PlayerAudio Regulator Switch` がManual Syncのため、VRC ObjectSyncと共存するための措置です。

- Linked Switch : ここに指定した `PlayerAudio Regulator Switch` に向けてプレイヤーを登録/解除します
- Assign Event : このイベントが発火した時にローカルプレイヤーを登録します
  - On Pickup : このピックアップオブジェクトをピックアップした時に実行します
  - On Pickup Use Down : このピックアップオブジェクトをピックアップ中にトリガーした時に実行します
  - On Pickup Use Up : このピックアップオブジェクトをピックアップ中、トリガーを解放した時に実行します
  - On Drop : このピックアップオブジェクトを手放した時に実行します
- Release Event : このイベントが発火した時にローカルプレイヤーを解除します
  - On Pickup : このピックアップオブジェクトをピックアップした時に実行します
  - On Pickup Use Down : このピックアップオブジェクトをピックアップ中にトリガーした時に実行します
  - On Pickup Use Up : このピックアップオブジェクトをピックアップ中、トリガーを解放した時に実行します
  - On Drop : このピックアップオブジェクトを手放した時に実行します

### PARListController

このコンポーネントと一緒にコライダーを付けて、インタラクトスイッチとして `PlayerAudio Regulator List` を操作できるようにする補助コンポーネントです。

- Target List :  ここに指定した `PlayerAudio Regulator List` に向けてプレイヤーを登録/解除します
- Switch Mode : このオブジェクトをインタラクトした時の挙動です
  - Assign : インタラクトしたプレイヤーを指定した `PlayerAudio Regulator List` に登録します
  - Release : インタラクトしたプレイヤーを指定した `PlayerAudio Regulator List` から解除します
  - Release All : 指定した `PlayerAudio Regulator List` に登録されている全プレイヤーを解除します

## サンプル

以下のワールドにサンプルを設置しています。  
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b