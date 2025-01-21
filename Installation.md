# 導入手順

## リポジトリーのインポート

VCC(VRChat Creator Companion)または[ALCOM](https://vrc-get.anatawa12.com/ja/alcom/)をインストール済みの場合、以下の**どちらか一つ**の手順を行うことでMimyLabのリポジトリーをインポートできます。  
(ALCOM利用者は適宜読み替えてください)  

> [!NOTE]
> 既にインポートしている場合はこの手順をスキップできます。[VPMパッケージのインポート](#vpmパッケージのインポート)へ進んでください。

- <https://vpm.mimylab.com/> へアクセスし、「Add to VCC」から`https://vpm.mimylab.com/index.json`を追加
- VCCのウィンドウで`Setting - Packages - Add Repository`の順に開き、`https://vpm.mimylab.com/index.json`を追加

![Add Repository](https://github.com/mimyquality/FukuroUdon/assets/86596687/1b47a20d-0c9e-4503-a8ad-71951f482830)

[VPM CLI](https://vcc.docs.vrchat.com/vpm/cli/)を使用してインポートする場合、コマンドラインを開き以下のコマンドを入力してください。

```text
vpm add repo https://vpm.mimylab.com/index.json
```

## VPMパッケージのインポート

VCCから任意のプロジェクトを選択し、「Manage Project」からManage Packages画面に移動します。  
読み込んだパッケージが一覧に出てくるので、 **Fukuro Udon** の右にある「＋」ボタンを押すか「Installed Version」から直接バージョンを選ぶことで、プロジェクトにインポートします。  
![vcc_userpackages_add](https://github.com/mimyquality/FukuroUdon/assets/86596687/6411972a-9805-4e4a-8042-5ab9e7e58a63)

リポジトリーを使わずに導入したい場合は、[Release](https://github.com/mimyquality/FukuroUdon/releases)からunitypackageファイルをダウンロードして、プロジェクトにインポートしてください。  

> [!WARNING]
> VPM版Fukuro Udonパッケージをインポートする前に、[BOOTH版アセット](https://mimyquality.booth.pm/item_lists/rdaT1p1m)からインポートしたものは予め削除しておいてください。

## 利用方法

パッケージは *Assets* フォルダーではなく *Packages* フォルダーに展開されるようになります。サンプルPrefabもここに含まれています。  
また、特定のU#スクリプトを決め打ちで使いたい場合は、付けたいオブジェクトの「Add Component」ボタンからスクリプト名で検索してアタッチするのでもOKです。  
![fukuroudon_location](https://github.com/mimyquality/FukuroUdon/assets/86596687/01bc447e-8757-4040-b1b0-687bebe86427)

## FukuroUdonスクリプトへの参照方法

本VPMは、モジュール構造を尊重したいのと、最適化の観点から、 Auto Referenced オフにしています。

参考： [Assembly Definitionを利用するべきシチュエーション](https://qiita.com/toRisouP/items/d206af3029c7d80326ed#assembly-definition%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%81%B9%E3%81%8D%E3%82%B7%E3%83%81%E3%83%A5%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3)

この状態のFukuro Udon内のU#スクリプトにアクセスする方法としては2パターンあります。

### 直接クラス名の型を使用せずに、UdonBehaviourのメソッドを使う

引数のない関数であれば `UdonBehaviour.SendCustomEvent("関数名")` で実行可能です。  
変数に対しては `UdonBehaviour.GetProgramVariable("変数名")` / `UdonBehaviour.SetProgramVariable("変数名", 値)` で実行可能です。  

### Fukuro Udonを参照するAssembly Definitionを定義する

こちらは最初の設定が少々複雑ですが、一度設定してしまえばこのフォルダー内のスクリプトからはFukuroUdon内のスクリプトにアクセスできるようになります。  

1. ご自身のU#スクリプトを纏めたフォルダーに、 **Assembly Definition** ファイルと **U# Assembly Definition** ファイルを設定します。ファイル名は同じにしてください。
2. **Assembly Definition** の *Assembly Definition References* に、FukuroUdonのasmdefを追加します。
3. **Assembly Definition** の *Assembly Definition References* に、UdonSharpRuntimeやその他必要なasmdefを追加していきます。
4. **U# Assembly Definition** の *Source Assembly* に **Assembly Definition** ファイルをセットします。

参考： <https://vrclibrary.com/wiki/books/varneons-udonsharp-development-practices/page/assembly-definitions>

> [!NOTE]
> このAssembly Definitionファイルの Auto Referenced は有効にしても大丈夫です。  

![image](https://github.com/mimyquality/FukuroUdon/assets/86596687/a1ec2d3b-9caf-4e6d-a0a1-54104edb6f22)
