- GitHubにログイン

# 公開用のリポジトリを作成する
- 右上の[+]を押して、[New repository]を選択
- Repository name欄に、作品の名前を半角英数で入力(すべて小文字で、単語の区切りはハイフン＝ケバブケース）
- Descriptionは空欄でよい(あとで書くので)
- [Public]のまま
- [Initialize this repository with a README]にチェックを入れる
- [Add .gitignore: None]をクリックして、Unityであれば、Unity。Visual StudioならVisual Studioを選択
- ライセンスはあとで検討するので、ここでは[The Unlicense]にしておく
- [Create repository]を押す

# リポジトリ用のGitHub Pagesの設定を行う
- [Settings]を押す
- [GitHub Pages]欄の[Source]の[None]をクリックして、[master branch]に変更して、[Save]を押す

以上で、リポジトリ用のGitHub Pagesが作成される。

http://自分のアカウント.github.io/リポジトリ名 にアクセスしてみよう。(例 http://tanakaedu.github.io/sakuhinmei-mei ) README.mdがWebページとして、表示されるはず。

# 公開用のファイルを作成
- Unityで、自分の作品を起動
- [File]>[Build Settings]を選択
- [Scenes in Build]欄が空の場合は、利用するSceneファイルをすべて[Project]ビューからドラッグ＆ドロップする
- [Platform]から[WebGL]を選択して、[Switch Platform]を押して、切り替わるのを待つ
- [Player Settings]を押す
- [Inspector]ビューで[Company Name]に自分の名前などを、半角英数で設定(大文字小文字を混ぜる キャメルケース でつける)
- [Product Name]に作品名を、半角英数で入力(キャメルケース)
- もしあれば、アイコンを Default Icon欄にドラッグ＆ドロップ(なければよい)
- [Resolution and Presentation]欄をクリックして開く
- [WebGL Template]は、どちらでもよい。フルスクリーンをやるなら、デフォルトのままでよい
- [Resolution]欄の[Default Screen Width]と[Default Screen Height]を設定。Heightの方を400程度にするとちょうどよさそう。幅は、400に対して、自分の作品のサイズで合わせる

以上設定したら、[Build And Run]でビルドする。

- フォルダーの選択画面が表示されるので、[新しいフォルダー]で、新しいフォルダーを作成して、作品名などの名前にして、選択する

## 失敗した場合・・・以下に注意
- ファイル名に、日本語が含まれていないこと
- パスの中に、日本語が含まれていないこと(ドキュメント内の Unity Projects フォルダー内で作業することを推奨)
 

# GitHubにGitHub Pagesのプロジェクトを追加
作成したリポジトリーを、手元のPC(ローカルPC)にダウンロード(クローン)する。

- GitHubで作品ページを開いて、右のほうにある[Clone or Download]ボタンを押す
- しばらくまって、GitHub Desktopが開くのを待つ
- GitHub Desktopが開いたら、クローン先を聞かれるので、特に何もなければそのままOKする(ドキュメント>GitHubフォルダーが選択される)

## 必要なファイルをコピーする
画像とUnityでビルドしたWebGLのファイルを、上記のフォルダーにコピーする。

- GitHub Desktopの左からリポジトリー名を右クリック>Open in Explorer を選択
- Explorerが開くので、新しいフォルダーを選択して、名前を images にする
- 作成した images フォルダーに、作成しておいた、作品のスクリーンショット画像をコピーする
- Unityでビルドした WebGL のフォルダーも、同フォルダー内にコピー

## ページを作成する
README.md が、トップページのマークダウンファイルなので、これを編集して、作品ページにする。

- README.md を右クリック>[Open with Atop]を選択して、Atomで開く
  - 上記のメニューがない場合は、Atomを起動して、以下で開く
  - [File]>[Open Folder...]
  - GitHubのページを開いているExplorerを表示して、上のアドレスバーをクリックして、パスをコピー
  - Atomに戻って、フォルダー欄を右クリックして貼り付けて[Enter]を押す
  - [フォルダーの選択]を押す
- Atomの左側のメニューからプロジェクト名をクリックして、開く
- README.mdをクリックして、開く
- README.mdを右クリックして、[Markdown Preview]を選択して、プレビューする

以上で、準備完了。あとは、作品ページを作成する。

```markdown
# 見出し
- が箇条書き
1. が番号つき
img で[Enter]キーでイメージの記法が表示される。[]内に画像名、()内に、画像のパスを設定
```

# GitHubにデプロイ(Deploy)
- 作成した README.md を上書き保存
- GitHub Desktopに切り替える
- 上の[Changes]をクリック
- Summaryにコミットメッセージを入力(例 GitHub Pagesファイルの追加)
- [Commit to master]をクリック
- 右上の[Sync]を押す

以上で、GitHubにアップロード(デプロイ)が完了する。

http://アカウント名.github.io/リポジトリー名　で、ページが見れる。

たとえば、アカウントが tanakaedu で、リポジトリー名が sakuhinmei-mei のときは

http://tanakaedu.github.io/sakuhinmei-mei/

## 修正
実際のページは、 Atom のプレビューとはデザインが異なるので、イメージどおりのページになっていないだろう。

修正は、 Atom に戻って、 README.md を再編集して、上書き保存>GitHub DesktopでCommit>Syncする。


