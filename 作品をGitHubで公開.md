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

