ここではJSF研修の事前準備として、JSFを用いたWebアプリケーション開発ができる開発環境の構築、本研修で使用するプロジェクトのインポートを実施します。
作業内容は以下の通りです。

* Eclipseインストール
* JSF研修用プロジェクトのインポート
* APサーバーの起動

## Eclipseインストール

Eclipseをインストールします。ここではEclipse本体とプラグインの日本語化をサポートする「**Pleiades**」プラグインを使用します。
以下でWindowsとMacOS、それぞれについて説明します。

#### Windows
「**Pleiades**」プラグインおよび開発に便利なプラグインがEclipse本体に同梱された「**Pleiades All in One**」をインストールします。

1. 以下いずれか自分の環境に合うものをダウンロードします。  
    * 32bit版  
       http://ftp.jaist.ac.jp/pub/mergedoc/pleiades/4.7/pleiades-4.7.1-java-win-32bit-jre_20171019.zip 
    * 64bit版  
       http://ftp.jaist.ac.jp/pub/mergedoc/pleiades/4.7/pleiades-4.7.1-java-win-64bit-jre_20171019.zip 

#### MacOS
「**Pleiades**」プラグインおよび開発に便利なプラグインがEclipse本体に同梱された「**Pleiades All in One**」をインストールします。

1. 以下いずれか自分の環境に合うものをダウンロードします。  
    * 64bit版  
       http://ftp.jaist.ac.jp/pub/mergedoc/pleiades/4.7/pleiades-4.7.1-java-mac-jre_20171019.dmg 

1. ダウンロードしたファイルを展開後のフォルダ構成が以下の様になるように展開します。
```
C
└─pleiades
      │  pleiades-e4.7-java-jre_20171019
      │
      ├─.metadata.default
      ├─eclipse
      ├─java
      └─tomcat
```

## JSF研修用プロジェクトのインポート

本研修で使用するプロジェクトをダウンロードし、Eclipse上にインポートします。

1. 下記URLへアクセスします。
    * https://github.com/sitoolkit/self-learning-jsf
1. 画面右上の「**Download ZIP**」ボタンをクリックし、研修用プロジェクトをZip形式でダウンロードします。  
![download-zip-button](https://github.com/sitoolkit/self-learning-jsf.wiki/img/Home/download-zip-button.png)
1. 「**ファイル**」メニュー＞「**インポート**」をクリックします。  
![open-import-dialogue](img/Home/open-import-dialogue.png)
1. 「**既存プロジェクトをワークスペースへ**」を選択し、「**次へ**」ボタンをクリックします。  
![open-existing-project-import](img/準備/open-existing-project-import.png)
1. 「**アーカイブ・ファイルの選択**」を選択し、1でダウンロードしたZipファイルを指定します。「**プロジェクト**」ペイン内でインポート対象のプロジェクトにチェックが入っていることを確認し、「**完了**」ボタンをクリックします。  
![select-existing-project](img/準備/select-existing-project.png)

## APサーバーの起動

1. プロジェクトフォルダ右クリック＞「**実行**」＞「**Maven ビルド(8)**」をクリックします。  
![open-running-configuration-no-shortcut-key](img/準備/open-running-configuration-no-shortcut-key.png)
1. 「**構成の選択**」ダイアログで、「**myproject_00_was-liberty-run : package liberty:run-server**」を選択し、「**OK**」ボタンをクリックします。  
![running-configuration](img/準備/running-configuration.png)

また、ショートカットキーを使って起動構成を選択することにより、APサーバーの起動・停止操作に、素早くアクセスできます。
操作方法については[「Eclipseの便利な使い方（起動構成を素早く実行する）」](http://monodev2.cloudapp.net/gitbucket/monocrea/self-learning-jsf/wiki/Eclipse%E3%81%AE%E4%BE%BF%E5%88%A9%E3%81%AA%E4%BD%BF%E3%81%84%E6%96%B9)を参照してください。

上記を実行すると、Webアーカイブの生成、APサーバー(WebSphere Liverty)のインストール、サーバーインスタンスの起動が行われます。
以下のようなログが確認できればOKです。  

```
          :
[INFO] --- maven-war-plugin:2.2:war (default-war) @ myproject ---
[INFO] Packaging webapp
[INFO] Assembling webapp [myproject] in [C:\pleiades\workspace\myproject\target\myproject-0.0.1-SNAPSHOT]
[INFO] Processing war project
[INFO] Copying webapp resources [C:\pleiades\workspace\myproject\src\main\webapp]
[INFO] Webapp assembled in [57 msecs]
[INFO] Building war: C:\pleiades\workspace\myproject\target\myproject-0.0.1-SNAPSHOT.war
[INFO] WEB-INF\web.xml already added, skipping
[INFO] 
[INFO] --- liberty-maven-plugin:1.1:run-server (default-cli) @ myproject ---
[INFO] CWWKM2102I: artifact based assembly archive : com.ibm.websphere.appserver.runtime:wlp-javaee7:null:8.5.5.9:zip を使用しています。
[INFO] CWWKM2102I: installDirectory : C:\pleiades\workspace\myproject\target\liberty\wlp を使用しています。
[INFO] CWWKM2102I: serverName : defaultServer を使用しています。
[INFO] CWWKM2102I: serverDirectory : C:\pleiades\workspace\myproject\target\liberty\wlp\usr\servers\defaultServer を使用しています。
[INFO] Installing assembly...
[INFO] Expanding: C:\Users\Yu\.m2\repository\com\ibm\websphere\appserver\runtime\wlp-javaee7\8.5.5.9\wlp-javaee7-8.5.5.9.zip into C:\pleiades\workspace\myproject\target\liberty
          :
[INFO] Java HotSpot(TM) 64-Bit Server VM バージョン 1.8.0_74-b02 (ja_JP) で、defaultServer (WebSphere Application Server 8.5.5.9/wlp-1.0.12.cl50920160227-1523) を起動しています
[INFO] [AUDIT   ] CWWKE0001I: サーバー defaultServer が起動されました。
[INFO] [AUDIT   ] CWWKE0100I: この製品は、開発使用向け、および限定的な実動使用向けにライセンスが交付されています。全ライセンス条項は以下で表示可能です: https://public.dhe.ibm.com/ibmdl/export/pub/software/websphere/wasdev/license/base_ilan/ilan/8.5.5.9/lafiles/ja.html
[INFO] [AUDIT   ] CWWKZ0058I: アプリケーションの dropins をモニター中です。 
[INFO] [警告      ] DSRA0174W: 警告: GenericDataStoreHelper が使用されています。
[INFO] [AUDIT   ] CWWKT0016I: Web アプリケーションが使用可能です (default_host): http://localhost:8080/
```

#### Webアプリケーションの動作確認

APサーバーが起動した状態でWebアプリケーションのURL http://localhost:8080/ へアクセスします。この時点では、以下の画面が出力されればOKです。  
![check-web-application](img/準備/check-web-application.png)


#### 【補足】APサーバーの停止

APサーバーを停止したい場合は、「**APサーバーの起動**」冒頭の手順、もしくは下記補足のショートカットで「**構成の選択**」ダイアログを開き、「**myproject_01_was-liberty-stop : liberty:stop-server**」を実行します。
