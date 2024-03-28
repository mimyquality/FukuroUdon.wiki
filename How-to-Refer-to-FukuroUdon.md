# FukuroUdonスクリプトへの参照方法

本VPMは、モジュール構造を尊重したいのと、最適化の観点から、 Auto Referenced オフにしています。

参考： [Assembly Definitionを利用するべきシチュエーション](https://qiita.com/toRisouP/items/d206af3029c7d80326ed#assembly-definition%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%81%B9%E3%81%8D%E3%82%B7%E3%83%81%E3%83%A5%E3%82%A8%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3)

この状態のFukuro Udon内のU#スクリプトにアクセスする方法としては2パターンあります。

## 直接クラス名の型を使用せずに、UdonBehaviourのメソッドを使う

引数のない関数であれば `UdonBehaviour.SendCustomEvent("関数名")` で実行可能です。  
変数に対しては `UdonBehaviour.GetProgramVariable("変数名")` / `UdonBehaviour.SetProgramVariable("変数名", 値)` で実行可能です。  

## Fukuro Udonを参照するAssembly Definitionを定義する

ご自身のU#スクリプトを纏めたフォルダーに、 **Assembly Definition** ファイルと **U# Assembly Definition** ファイルを設定します。ファイル名は同じにしてください。  
こちらは最初の設定が少々複雑ですが、一度設定してしまえばこのフォルダー内のスクリプトからはFukuroUdon内のスクリプトにアクセスできるようになります。  

> [!NOTE]
> このAssembly Definitionファイルの Auto Referenced は有効にしても大丈夫です。  

参考： https://vrclibrary.com/wiki/books/varneons-udonsharp-development-practices/page/assembly-definitions