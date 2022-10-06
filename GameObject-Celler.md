# 概要

VRChatのSDK3ワールドに置いて、多量のオブジェクトのアクティブを管理するギミックです。  
主に店舗系ワールドのグラスや料理等、ピックアップオブジェクトの出し入れに使う想定です。

有り体に言うと、VRC Object Poolを操作するU#スクリプトセットです。以下の機能が含まれます。  
- ObjectPoolに登録したオブジェクトを1つずつ取り出すスイッチ
- ObjectPoolに登録したオブジェクトを一括で消すスイッチ
- ObjectPoolに登録したオブジェクトが触れると消せるコライダー (ゴミ箱的に使えます)

以下のワールドにサンプルを設置しています。  
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b

本UnityPackageは Assets > MimyLab > GameObjectCeller に展開されます。
プレハブをHierarchyに置いたら、ObjectPoolオブジェクトのVRC Object PoolコンポーネントにあるPoolスロットに管理したいオブジェクトを登録することで、ギミックの対象になります。
それぞれのスイッチの子にある仮メッシュオブジェクトを消して好きな見た目のスイッチに差し替え、コライダーサイズを調整してお使いください。
Poolスロットに登録したオブジェクトは自動で非アクティブになるため、Scene上で非表示にしておく必要はありません。
また、アクティブ状態は同期しますが、位置同期はスポーンした時にしかしないため、必要に応じて登録オブジェクトにVRC Object Syncコンポーネントを追加してください。

ver3.0以降は、他のU#から使いやすいよう構造を大きく変え、VRCObjectPoolの代わりにObjectPoolManagerとやりとりする形にしました。
VRCObjectPoolのエイリアスとなるメソッド・プロパティを含む、以下の追加メソッドとプロパティが扱えます。
・(GameObject[])Pool　…VRCObjectPool.Poolのエイリアスです
・(Vector3[])StartPosition　…VRCObjectPool.startPositionのエイリアスです
・(Quaternion[])StartRotation　…VRCObjectPool.startRotationのエイリアスです
・(GameObject)LastSpawnedObject　…最後にスポーンしたオブジェクト、一度もTryToSpawnに成功していない場合はnull
・(int)CountAll　…有効なプールオブジェクトの総数
・(int)CountActive　…アクティブになっているオブジェクトの数
・(int)CountInactive　…非アクティブになっているオブジェクトの数
・Shuffle()　…VRCObjectPool.Shuffle()のエイリアスです
・TryToSpawn()　…VRCObjectPool.TryToSpawn()のエイリアスです、返り値：スポーンに成功した時はそのGameObject、それ以外はnull
・SpawnAll()　…プール内の全てのオブジェクトが出るまでTryToSpawnします、返り値：スポーンに成功したGameObjectが含まれたGameObject[]配列
・Return(GameObject)　…VRCObjectPool.Return(GameObject)のエイリアスです
・Return()　…プールの要素番号が最も若いアクティブオブジェクトをReturnします
・Return(int)　…Returnするオブジェクトをプールの要素番号で指定してReturnします
・ReturnAll()　…全てのプールオブジェクトをReturnします

【利用規約】
Copyright (c) 2022 Mimy Quality
Released under the MIT license
https://opensource.org/licenses/mit-license.php

【更新履歴】
[2022/10/2] ver3.0.1
TryToSpawn()とSpawnAll()メソッドに返り値を実装しました

[2022/9/30] ver3.0.0
VRC Object Poolを継承っぽく拡張管理するObjectPoolManagerを追加し、スイッチ類のスクリプトもそれに合わせて書き換えました。
過去バージョンと互換性が無いため、1度削除してから再インポートしてください。

[2022/8/2] ver2.0.1
その必要が無かったので、UdonスクリプトのSynchronization MethodをManual→Noneに変更
SpawnSwitchのシャッフルを有効にする変数名をShuffle When Spawningに変更
GameObjectCellerのプレハブから仮メッシュを削除し、仮メッシュを追加したGameObjectCeller_sampleプレハブバリアントを追加しました。なるべくプレハブ構造を壊さずに仮メッシュを置き換えられるようにする措置です

[2022/7/31] ver2.0.0
リリース(U#1.0用)

[2022/7/31] ver1.0.0
リリース(U#0.20.3用)