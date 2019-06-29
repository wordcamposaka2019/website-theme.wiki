WordCampサイトは、ローカル環境で開発することができます。

## 開発環境
* [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV)
* [vccw](http://vccw.cc/)
* [Wocker](https://wckr.github.io/)
* [Local by FlyWheel](https://local.getflywheel.com/)

他にもいろいろあるかと思いますので、ご自身で使いやすいものを選んだらいいと思います。

**なお、WordCamp Osaka 201９ では [vccwをカスタマイズしたもの](https://github.com/wordcamposaka2019/wc-vccw) を利用しています**

## 構築の際の注意
* WordCampサイトはマルチサイトで構築されています。
* WordCamp用のプラグインが必要です

### マルチサイト
WordCampサイトはマルチネットサーク上に構成されいますので、構築の際もマルチサイトにしてください。
マルチサイトでないと動かないプラグインも利用します。

### WordCampサイト用のプラグイン
WordCampサイトには、WordCampサイト用のプラグインが予めインストールされています。

開発環境ではインストールされていませんので、これをダウンロードしてきます。

（[WordCamp Osaka 201９ の開発環境](https://github.com/wordcamposaka2019/wc-vccw) ではプラグインを自動でダウンロードするようにしています)

#### 公式リポジトリにあるプラグイン
* [Gutenberg](https://wordpress.org/plugins/gutenberg/)
* [CampTix Event Ticketing](https://wordpress.org/plugins/camptix/)
* [CampTix PagSeguro](https://wordpress.org/plugins/camptix-pagseguro/)
* [CampTix PayFast Payment Gateway](https://wordpress.org/plugins/camptix-payfast-gateway/)
* [CampTix Network Tools](https://wordpress.org/plugins/camptix-network-tools/)
* [Email Post Changes](https://wordpress.org/plugins/email-post-changes/)
* [Jetpack](https://wordpress.org/plugins/jetpack/)
* [WP Multibyte Patch](https://wordpress.org/plugins/wp-multibyte-patch/)
* [WordPress Importer](https://wordpress.org/plugins/wordpress-importer/)
* [Tagregator](https://wordpress.org/plugins/tagregator/)

#### 公式リポジトリにないプラグイン(通常)
SVNのリポジトリからダウンロードします
* https://meta.svn.wordpress.org/sites/trunk/wordcamp.org/public_html/wp-content/plugins/

#### 公式リポジトリにないプラグイン(mu-plugin)
`mu-plugin`内に以下SVNリポジトリのプラグインをすべて入れます
* https://meta.svn.wordpress.org/sites/trunk/wordcamp.org/public_html/wp-content/mu-plugins/