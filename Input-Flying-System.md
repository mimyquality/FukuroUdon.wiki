## 概要

## パッケージ内容

## 使い方

## 高度な使い方

## サンプル

以下のワールドにサンプルを設置しています。
https://vrchat.com/home/world/wrld_4b7ed36e-c436-409f-9f87-8a6f4c80e79b


VRChatのSDK3ワールドに置くことで、コントローラー(キーボード)の入力のみで飛行移動ができるようになるギミックです。
空中に居る間にジャンプボタンを押す(いわゆる2段ジャンプする)と飛行状態になり、プレイヤー重力と移動操作が専用のものに切り替わります。地面に着地すると通常歩行状態に戻ります。
VRモード：移動操作(左サムスティック)で水平移動、視点操作(右サムスティック)の上下で昇降移動します。ジャンプ操作で上昇移動します。
DTモード：移動操作(WASDキー)で水平移動、QキーとEキーで昇降移動します。ジャンプ操作(Spaceキー)で上昇移動します。

【内容物】
・Unitypackage
　├Scripts　…UdonSharpスクリプト本体が入っています。
　├InputFlyingSystem　…本体のプレハブです。
・README

【導入にあたって】
(ver1.0)本ギミックはU#スクリプトで書かれています。最新のVRCSDK3-WORLDに加えて、U#(UdonSharp)0.20.3をインポートしてからご利用ください。
VRCSDK： https://vrchat.com/home/download
U#： https://github.com/vrchat-community/UdonSharp

(ver2.0以降)本ギミックはU#1.xで書かれており、U#0.20.3との互換性がありません。Creator Companionよりプロジェクトのマイグレーションが必要です。不可逆変換のため、注意してください。
VCC： https://vrchat.com/home/download

本UnityPackageは Assets > MimyLab > InputFlyingSystem に展開されます。
プレハブをHierarchyに置くだけで飛行システムが使えるようになります。

[UdonBehaviourのパラメーターについて]
Enable Flight　…飛行システムを有効にします
Flip Input　…昇降操作の入力を反転します
Flight Speed　…飛行状態の最高移動速度
Flight Gravity　…飛行状態のプレイヤーに掛かる重力値
Damp Time　…飛行中、移動入力を止めた際の制動力

Dead Zone　…飛行中に入力を受け付ける閾値

Rise Key Code　…デスクトップモードの飛行移動で、上昇操作に使うキー。デフォルトはQ
Fall Key Code　…デスクトップモードの飛行移動で、下降操作に使うキー。デフォルトはE