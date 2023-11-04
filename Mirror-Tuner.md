## 概要

従来のミラースイッチは、複数の設定済みミラープレハブを切り替えて使うものが殆どでした。  
このギミックでは、単一のミラーの設定をUdonから直接書き換え操作する事ができます。  

有り体に言うと、 `VRC Mirror Reflection` を操作するU#スクリプトセットです。

## 導入手順

[README](../blob/main/README.md)  

プレイヤーオンリーミラーには [VRCPlayersOnlyMirror (背景なし No background)](https://booth.pm/ja/items/2685621) のシェーダーを使用しています。
このギミックをそのまま使う場合は、こちらも追加でインポートしてください。

## パッケージ内容

- `VRC Mirror Reflection` をUdonから操作しやすくするマネージャーコンポーネント
- VRCMirrorに関連する設定を持っておくプロファイルコンポーネント
- 各種操作スイッチ

## 使い方

*Samples/MirrorTuner* フォルダー内にあるプレハブをHierarchyに置いて、良い感じに位置調整してください。また、ワールドの雰囲気に合わせてスイッチのテキストやメッシュはお好みで改変してください。  
*Profile* オブジェクト内の各ミラープロファイルの設定を調節する事で、そのプロファイルに切り替えた時に、その内容がミラーに反映されます。  
プロファイルオブジェクトを増減させた場合は、 *Mirror* オブジェクトの `Mirror Tuner` コンポーネントの配列も増減させてください。なお、 `Mirror Profile Change Switch`  のターゲット番号が指定するものは、この配列番号です。  
![image](https://github.com/mimyquality/FukuroUdon/assets/86596687/a645c9db-bd2e-49b5-8577-f13da9be9a65)

## 高度な使い方

### MirrorTuner


### MirrorProfile


### MirrorProfile ChangeSwitch


### Mirror ToggleSwitch
インタラクトする度に、 *Target List* にセットした全オブジェクトのアクティブ状態を反転するスクリプトです。  
ミラー専用のような名前になっていますが，汎用的に使えます。