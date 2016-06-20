==============================================================================

# Ss5ConverterToSSAJSON v1.0.0

  Copyright(C) Web Technology Corp. All rights reserved.

==============================================================================

## <a name="summary">概要  
- SsKeyBindingEditorとは  
SpriteStudio5.6に搭載されたショートカットキーカスタマイズ機能のキー設定を行うツールです。  
どのようなショートカットがあるのかを把握する事ができます。  
これらを使いやすいようにカスタマイズしていただく事で作業の効率化が期待できます。  
  
- 免責事項  
本ソフトウェアはベータ版であり、動作検証、評価を目的として配布しているため、何らかの不具合が含まれている可能性があることをご了承いただいた上で、ご利用いただきますようお願い致します。  
予期しない不具合を含んでいる可能性がありますので、事前にデータのバックアップを取得するなど、ユーザー様の責任においてご利用ください。 ベータ版を利用することで発生したユーザー様の損害については、ウェブテクノロジは一切の責任を負いません。

## <a name="acquisition">取得方法
- リポジトリの Tools フォルダの下の SsKeyBindingEditor.zip が実行ファイルのアーカイブです。  
 以下からダウンロードして下さい。  
  - Windows版  
 [ダウンロード](https://github.com/SpriteStudio/SsKeyBindingEditor/blob/master/Tools/SsKeyBindingEditor.zip?raw=true)  
  - Mac版  
 [ダウンロード](https://github.com/SpriteStudio/SsKeyBindingEditor/blob/master/Tools/SsKeyBindingEditor_Mac.zip?raw=true)  

## <a name="behavior">動作を確認している環境  
- 動作を確認しているOSのバージョン  
  Windows版	：7、8.1  
  「MSVCR110.dllがないため、プログラムが開始できません」と表示され実行できない場合は[こちらのFAQ](https://github.com/SpriteStudio/PSDtoSS/issues/11)を参照してください。  

  Mac版	：10.11.1  
  アプリケーションに入れずに解凍したフォルダのままお使いください。  

## <a name="procedure">使い方  
- **ご注意：カスタムの設定ファイルを作るためにログインユーザー毎に一度 SpriteStudio の v5.6 以降を起動する必要があります。**

1. SsKeyBindingEditorを実行しショートカットキー設定ファイルを選択します。  
  - キー設定ファイル選択ボタンを押す  
    SpriteStudio(v5.6以降)の起動時に作成されるSsKeyBindings.xmlを選択します。  
    ファイルの読み込みに成功するとショートカットキー一覧が表示されます。
    - Windowsでは以下のフォルダに作成されます。  
      ドキュメント/SpriteStudio/  
    - MacOSXでは以下のフォルダに作成されます。  
      書類/SpriteStudio/  

1. キー設定を編集します。  
  同じキー設定を複数設定する事はできません。エラーメッセージを元に修正してください。  
  - プリセットファイルを読み込むボタン  
    ショートカットキー設定をプリセットファイルの内容に変更します。
    適用する場合は現在の設定を保存するボタンを押してください。  

1. SpriteStudioに反映させる  
  - 現在の設定を保存するボタン  
    設定を保存しSpriteStudioに反映させます。  
    こちらを押さずにアプリケーションを終了すると変更が失われてしまうのでご注意ください。  
    変更後に次回SpriteStudioを起動するとキー設定が反映されます。  

- 設定の保存  
終了ボタンを押して終了する事でキー設定ファイルのパスが保存されます。  
コンバータのフォルダに作成されるconfigファイルを削除すると設定が初期化されます。  

## <a name="osshortcut">OS固有の操作一覧  

各OSには固有のショートカットキーが存在しており、これらと設定が同じ場合OSの操作が優先されます。  
以下のページを参考に操作が同じにならないようにショートカットキーをカスタマイズしてください。  
- Windows
  [https://www.microsoft.com/ja-jp/enable/products/keyboard/default.aspx?navIndex=4](https://www.microsoft.com/ja-jp/enable/products/keyboard/default.aspx?navIndex=4)
- Mac
  [https://support.apple.com/ja-jp/HT201236](https://support.apple.com/ja-jp/HT201236)  


## <a name="note">ご注意  

- ツールのフォルダにあるファイルを編集、削除しないでください。  
  SsStringTable.ja.dat、SsStringTable.en.datはツールの起動に必要なファイルです。編集、削除をしないでください。  

## <a name="limitatin">制限事項
- キー単体の指定が有効なのは、カテゴリが「フレームコントロールウィンドウ」などの「～ウィンドウ」固有のコマンドに限られます。  
  例えば「編集」カテゴリにある「コピー」に”C”キー単体を、「元に戻す」に”Z"キー単体を割り当てるようなことはできません。  
  これらのコマンドには、Ctrl などの修飾キーを指定してください。  
- Mac 固有の制限
  - 修飾キーに option キー単体を指定した場合、fn キーを押しながら、もしくは、メインメニューを出した状態でないと動作しませんのでご注意ください。  
  - テンキー(Num xxxの割り当て)は非対応となります。設定は可能ですが操作できませんのでご注意ください。  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SsKeyBindingEditor/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SsKeyBindingEditor/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SsKeyBindingEditor/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SsKeyBindingEditor/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SsKeyBindingEditor/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SsKeyBindingEditor]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。