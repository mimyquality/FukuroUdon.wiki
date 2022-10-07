## 概要

## パッケージ内容

## 使い方

## 高度な使い方

## サンプル

以下のワールドにサンプルを設置しています。
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b


VRChatのSDK3ワールドに設置できるギミック椅子です。
この椅子に座った際、以下の機能が使えます。
[VRモード]
視点入力(右サムスティック)の上下操作で座高が無段階に調整出来ます。トリガーを引きながらだと座深が無段階に調節出来ます。
視点入力(右サムスティック)の左右操作で椅子が横回転します。

[DTモード]
キーボードの↑↓キーで座高が無段階に調整出来ます。Shiftキーを押しながらだと座深が無段階に調節出来ます。
キーボードの←→キーで椅子が横回転します。

パラメーターからキャスター移動機能を有効にすると、以下の操作が機能します。
この機能を有効にする場合は、Seatオブジェクトの親オブジェクトにVRC ObjectSyncを追加してください。
[VRモード]
移動入力(左サムスティック)操作で椅子ごと移動します。
視点入力(右サムスティック)の左右操作で椅子ごと旋回します。
椅子から降りるのがジャンプになります。

[DTモード]
移動入力(WASDキー)で椅子ごと移動します。
キーボードの←→キーで椅子ごと旋回します。
椅子から降りるのがジャンプ(スペースキー)になります。


＊＊＊別途、椅子モデルをご用意ください。＊＊＊


【内容物】
・Unitypackage
　├Scripts　…UdonSharpスクリプト本体が入っています。
　├SwivelChair　…本体のプレハブです。
　├SwivelChair_example　…参考用に仮メッシュを追加したプレハブです。
　└SwivelChairWithCaster　…キャスター移動機能を有効にしたプレハブです。ルートオブジェクトにVRC ObjectSyncが追加されています。
・README

【導入にあたって】
SDK3ワールド用はU#スクリプトで書かれています。最新のVRCSDK3-WORLDに加えて、最新のU#(UdonSharp)をインポートしてからご利用ください。
VRCSDK： https://vrchat.com/home/download
U#： https://github.com/vrchat-community/UdonSharp

本UnityPackageは Assets > MimyLab > SwivelChair に展開されます。
プレハブをHierarchyに置いたら、Model_seatオブジェクトの中に椅子オブジェクトを、Model_Legオブジェクトの中に椅子の脚オブジェクトを入れてください。
Model_seatオブジェクト内に入れたオブジェクトが横回転時に一緒に回転します。
Model_Legオブジェクト内に入れたオブジェクトはこのギミックの影響を受けません。

[UdonBehaviourのパラメーターについて]
Enable Swivel　…横回転機能を有効にします。
Rotate Speed　…入力に対する横回転の速度[°/sec]

Enable Fix　…座点の調節機能を有効にします。
Fix Mode　…座点調節機能の制御モードを切り替えます。
　　0：座高調節に加えて、トリガー(Shift)中は座深調節になるモードです。(デフォルト)
　　1：座深(前後)調節のみにします。
　　2：座高(上下)調節のみにします。
Fix Speed　…入力に対する座高移動の速度[m/sec]
Max Hight　…座高の上限
Min Hight　…座高の下限
Max Forward　…前移動の上限
Max Back　…後ろ移動の上限

Enable Caster Move　…椅子ごと移動する機能を有効にします。
Move Speed　…入力に対する椅子移動の速度[m/sec]
Move Rotation Speed　…入力に対する椅子回転の速度[°/sec]

Dead Zone　…サムスティックの入力を受け付ける閾値