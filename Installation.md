# 導入手順

## リポジトリーのインポート

VCC(VRChat Creator Companion)をインストール済みの場合、以下の**どちらか一つ**の手順を行うことでMimyLabのリポジトリーをインポートできます。  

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
