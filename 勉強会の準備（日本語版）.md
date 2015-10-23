# 勉強会の準備

**必要なインストール**

    brew install mysql
    brew install typesafe-activator

JDK1.8も必要です。Javaのサイトからダウンロードしてインストールしてください。最後に、Mozilla Firefoxをインストールして欲しいです。一番最近のバージョンで大丈夫です。

**DB設定**

必要なDBを作ってください。普通に mysql -u root -p
そして

    create database blog_development;
    create database blog_test;

ちなみに、ローカルのmysqlはルートパスワードを使ってたら、一旦消してください。

**プロジェクト設定**

benkyoukai_2をgit cloneしてください。ダイレクトリーに入って、

    activator run

を流してください。ブラウザでlocalhost:9000にいけば、赤いエラーを見るはずです。

    This database requires migrations. [Apply this script now]

みたいなエラーが出ます。DBをマイグレーションするために、[Apply this script now]というボタンを押してください。押したら、アプリの画面は普通に出るはずです。

**テスト設定**

上が動いたら、テストも動くはずです。確認するために、

    activator

を流してください。そしてactivatorに入ってから、

    test-only tests.UnitSpecs
    test-only tests.RequestSpecs

を試してください。ちなみに、普通にactivator testを書いたら、ちゃんと動かない可能性があります。