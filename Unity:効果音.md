# 効果音データの準備
- WAVE、MP3、OGGなどで作成、あるいは入手する
- [Window]>[Asset Store]を開く
- [効果音]で検索して、[無料のみ」をクリック
- ログインして、ダウンロード>インポート

# 音を鳴らすキャラクターの準備
- [Hierarchy]ビューの[Create]から[3D Object]>[Sphere]を選択
- [Sphere]の名前を[Player]
- [Player]を選択
- 効果音をどれか１つドラッグして、[Player]の[Inspector]にドロップ(AudioSourceが１つ必要)

# 効果音を制御するスクリプトを作成
- [Player]の[Inspector]から[Add Component]>[New Script]で新しいスクリプト作成
- スクリプトの名前を[SEControl]
- SEControlをダブルクリックして、MonoDevelopで開く
- 以下の配列をクラス内に定義
>|cs|
	public AudioClip[] seLists;
||<
- Unityに戻って、鳴らしたい効果音をseListsに設定



