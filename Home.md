Welcome to the gaestatic wiki!

## 目的

スマホのアプリ配信を行いたい。特に iOS。

## 作成理由

* サーバを立てたくない。
* 頻度は少ないので低予算とする。
* 必要があれば都度課金で十分。
* 認証してダウンロードさせたい。といっても Basic認証レベルで良い。
* iOS の OTA は、https通信が必要。 SSLは、GAE (Google App Engine) の標準にある。
* Golang Studyには丁度いい。
* プロジェクトごとに設定環境は違うためライブラリー化する必要があった。
* お決まりの plist ファイル修正はしたくない。 (plist を動的に生成対応)
* 静的コンテンツ(iOS ipa, Android apkなど) のアップを簡単にできること。 GCSのみアップするだけでOK。
* plist URL を修正するだけでダウンロードインストールが可能となること。

そんなものが欲しかったので golang library にしてみました。

* GAE のアプリ内に同胞し、デプロイを行ってから配信する。
* GCS (Google Cloud Storage) 対応。
* ファイルサイズ storage client での制限で 32MBでしたが、 Blobstore に対応し解決されました。 
→ 超巨大なのとかは、多分問題があると思うが、今の所事足りています。
