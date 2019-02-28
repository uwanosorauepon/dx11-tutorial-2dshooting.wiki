# 概要

このチュートリアルはプログラミング未経験者向けではないC++/DirectX11講座です。
2Dシューティングゲームを作ることを目標とします。

本講座は[先輩が作成してくださったUnity講座](https://github.com/x68uec/unity-tutorial-2dshooting/wiki)を大いにリスペクトしています。最終的には見た目は同じものができる予定です。

現状サンプルコードのみ配置しています。「Sample/」ディレクトリ下にあります。

# Visual Studioの設定

## 頂点シェーダとピクセルシェーダーを生成できるようにする

本来は「追加 > 新しい項目」で「Visual C++ > HLSL」を選ぶと頂点シェーダやピクセルシェーダーが作れるのだが、Visual Studioのバグで作成できない問題。

2019年2月20日時点の最新版Visual Studio 2017では解決されていない模様。

### 解決方法

念のためVisual Studioを閉じてから作業する。

`C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\ItemTemplates`
の中の
`Microsoft.VisualStudio.VC.Templates.Pro.Resources.ja-JP.Item..vstman`
を開く。
このファイルのHeader、HullShader、PixelShader、VertexShaderの`RelativePathOnDisk`の中で
`1041\1041`のようになっているところを`1041`に修正する。

その後で、同フォルダ内から見て`VC\HLSL\1041\1041`内にあるものをすべて一つ上の階層(`VC\HLSL\1041`)内に移動する。

最後に「開発者コマンドプロンプト for VS 2017」で `devenv /updateconfiguration` を実行する。

Visual Studioを開いて、新規の項目として見えているか確認する。
見えてればOK。

### 参考
- [VisualStudio の HLSL テンプレートがおかしい](https://blog.techlab-xe.net/archives/5968)
- [VisualStudio の HLSL テンプレートがおかしい その2](https://blog.techlab-xe.net/archives/6079)
- [公式フォーラム](https://developercommunity.visualstudio.com/content/problem/324113/hlsl-templates-missing-in-v158.html)

## HLSL 入力補助ツールをインストールする

元々のVisual StudioのHLSLの入力補助がやる気ないので、
「ツール > 拡張機能と更新プログラム」から「HLSL Tools for Visual Studio」をインストールした。


# プロジェクトの設定

## Unicodeにする

プロジェクトのプロパティを開き、対象を「すべての構成」「すべてのプラットフォーム」とし、
「構成プロパティ > 全般」から文字セットを「Unicode文字セットを使用する」にした。

## HLSLコンパイラの出力先を変える

プロジェクトのプロパティを開き
設定対象を「すべての構成」、「すべてのプラットフォーム」に。
「HLSLコンパイラ」内の「オブジェクトファイル名」を `$(ProjectDir)data\%(FileName).cso` にした。
「デバッグ情報を有効にする」を「いいえ」、「最適化を無効にする」を「いいえ」にした。

:warning: プロパティの「HLSLコンパイラ」という項目はHLSLファイルを生成した後でないと出現しない点に注意。

# フォントの描画

DirectX11でのフォントの描画の流れは以下の通り。

- フォントのテクスチャを作成
- そのテクスチャを板ポリに張り付けて描画

フォントのビットマップデータはWinAPIの `GetGlyphOutline` で得て、
それをテクスチャに書き込んで描画することにした。
一度作成した文字のテクスチャを再度生成するのは無駄なので保持しておくべきで、
それを行っているのが `FontTextureMap` というクラス。

main関数内で変換行列をスクリーン座標系を表すものにして、
`DrawString` 関数を呼び出して描画している。
`DrawString` 関数内のフォントの描画位置は下記参考サイトを参照。

### 参考

- [高速フォント表示(DirectX9)](http://marupeke296.com/DXG_Font.html)
- [GetGlyphOutline関数のフォント位置](http://marupeke296.com/WINT_GetGlyphOutline.html)
- [スクリーン座標にテクスチャの一部を2D描画する仕組み](http://marupeke296.com/NGDV_No3_Sprite.html)