https://unity3d.com/jp/learn/tutorials/topics/cloud-build/your-first-cloud-build-project?playlist=17866

# 注意
無料版では1時間に1回しかビルドできない。基本的な開発はUnity Editor上のデバッグ動作で行い、Cloud Buildは変更がまとまったところで行う。

# プロジェクトの作成
- 事前にUnityのプロジェクトをGitHubにプッシュしておく
- https://build.cloud.unity3d.com/ を開く
- [Add New]を押して、Organizationから自分のアカウントを選択して、Project Nameにゲーム名(AndroidCloudTestなど)を入力して、[Create]

# クラウドビルドプロジェクトを、リモートリポジトリに接続
- 作成したプロジェクトを選択する
- [Overview]タブを選択
- [CLOUD BUILD]欄の[Enable Unity Cloud Build]ボタンを押す
- [Do it!]を押す
- [Server URL]欄に、GitHubのリポジトリのURLをコピーして張り付ける
  - GitHubを開いて、プロジェクトを表示
  - [Clone or download]ボタンを押して、[Clone with HTTPS]に表示されるURLを選択してコピー
  - コピーした内容を、Server URL欄に貼り付ける
- [SCM Type]が[GIT]なのを確認して、[Next Access]を押す
- プライベートリポジトリのときはSSHを聞かれる。公開時は次の手順に自動的に進む

# Unity Cloud Buildプロジェクトの設定
## デバッグ時の設定
- ビルドしたいターゲットのボタンを押す。今回はAndroidを選択
- 最初の画面はデフォルトのままで[Next:Credentials]に進む
- [Bundle ID]に、[jp.組織名.ゲーム名]を設定。たとえば、[jp.dat.androidcloudtest]
- [Choose Credentials]はデバッグは[Auto Generated Debug Keystore]を利用
- [Next:Build]でビルド開始
- ビルドが開始するまでしばらく待つ。1分ほど待ってもAdded to Queueのところに変更がなければ[ビルド開始]を押す
- 右の[Cancel]ボタンが変更されるまで待つ

これ以降、Unityで変更を加えて、GitHubに変更をコミットしてSyncするたびにビルドが自動的に実施される。

ビルド完了したら、apkファイルをダウンロードできるので、USBでAndroid端末を接続して、コピー後、何らかのファイラーアプリで起動すると、アプリを実行できる。

# 通知の設定
プロジェクト画面からCollaboratorsをスマホのメールアドレス宛に設定すると、ビルドが完了したときに、ダウンロードURLが添付されたメールが届くので、すぐにインストールして確認できる。

- Unity Cloud Buildの画面で、プロジェクトを選択
- プロジェクト名の下にあるコンボボックスから[Collaborators]を選択
- スマホのメールアドレスを[Enter email address]欄に入力して、[このユーザーを追加」ボタンを押して追加。複数のメンバーでやっているときは、メンバーのメールアドレスを一通り登録しておいてもよい(更新するごとにメールが届くので、無断で追加はやめよう)

以上設定したら、携帯に確認メールが届くので、本文の最初の方にあるリンクをクリックしてWebページを開いて、Unityアカウントでログインすると、Unity Cloud Buildのページが開く。過去のビルド結果をインストールすることができる.

メールが届かない場合は、迷惑メール設定で、[unity3d.com]を迷惑メールから外すこと。

Unityで何か変更して、GitHub Desktopでコミット＆syncしてしばらく待つ。自動的にビルドが開始して、完了すると携帯にメールが届くようになる。


## リリース時の設定
リリース時は、Keystoreを正式なものに入れ替える。
