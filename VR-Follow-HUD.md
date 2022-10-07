## 概要

## パッケージ内容

## 使い方

## 高度な使い方

## サンプル

以下のワールドにサンプルを設置しています。
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b


VRにおいて、視界にピッタリ張り付くHUD(Head Up Display、いわゆるオーバーレイ表示)はVR酔いに繋がると言われています。
このギミックは、VR酔い対策として、HUDをビューポイントの移動に遅延して追従させるUDONギミックです。
パラメーターで位置と回転を別々に設定でき、遅延させずに同期させる事も可能です。
また、追従箇所を指定する事ができるので、HUD以外の用途にも応用できます。

昨今のHMDは焦点距離がビューポイントから前方に2m程度で設定してあるそうです。
本ギミックに添付のサンプルは、ビューポイントから2m前方にワールドスペースのuGUIキャンバスが表示されるよう調整してあります。
なお、そのままだと2m以内にあるオブジェクトにUIが隠れてしまうので、必要な人は別途対策してください。
参考リンク：https://raspberly.hateblo.jp/entry/VrFollowHUD#UI%E3%81%8C%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AB%E9%9A%A0%E3%82%8C%E3%81%A6%E3%81%97%E3%81%BE%E3%81%86%E6%99%82%E3%81%AE%E5%AF%BE%E5%87%A6%E6%B3%95


＊＊＊表示したい内容は各自用意してください＊＊＊

【内容物】
・Unitypackage
　├Scripts　…UdonSharpスクリプト本体が入っています。
　├VRFollowHUD　…本体のプレハブです。
　└VRFollowHUD_example　…参考用に仮uGUIを追加したプレハブです。
・README

【導入にあたって】
SDK3ワールド用はU#スクリプトで書かれています。最新のVRCSDK3-WORLDに加えて、最新のU#(UdonSharp)をインポートしてからご利用ください。
VRCSDK： https://vrchat.com/home/download
U#： https://github.com/vrchat-community/UdonSharp

本UnityPackageは Assets > MimyLab > VRFollowHUD に展開されます。
プレハブをHierarchyに置くだけで、UDONスクリプトがアタッチさているオブジェクトがローカルプレイヤーに追従するようになっています。

[UdonBehaviourのパラメーターについて]
Tracking Point　…追従箇所を指定します。Head/Right Hand/Left Hand/Origin(プレイヤーの原点)から選択できます
VR Only　…有効にすると、デスクトップモードの時のみ位置と回転が遅延せずに同期します

Sync Potision　…有効にすると、位置が遅延せずに同期します
Follow Move Speed　…追いつく移動速度
Distance Range　…ここで設定した値以上離れなくなります[meter]
Move Threshold　…この値以上離れるまで追従しなくなります[meter]

Sync Rotation　…有効にすると、回転が遅延せずに同期します
Follow Rotate Speed　…追いつく回転速度
Angle Range　…ここで設定した値以上に角度が開いていると、回転速度が加速します
Rotate Threshold　…この値以上角度が開くまで追従しなくなります
Lock Roll　…有効にすると、Z軸回転のみ遅延せずに同期します
Lock Pitch　…有効にすると、X軸回転のみ遅延せずに同期します
Lock Yaw　…有効にすると、Y軸回転のみ遅延せずに同期します