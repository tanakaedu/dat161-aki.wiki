# 効果音データの準備
- WAVE、MP3、OGGなどで作成、あるいは入手する
- [Window]>[Asset Store]を開く
- [効果音]で検索して、[無料のみ」をクリック
- ログインして、ダウンロード>インポート

# 音を管理するゲームオブジェクトを作成
- [Hierarchy]ビューの[Create]から[3D Object]>[Sphere]を選択
- [Sphere]の名前を[Player]
- [Player]を選択
- [Add Component]>[Audio]>[AudioSource]を選択
- [Player]の[Inspector]から、[AudioSource]欄の[Play on Awake]のチェックをはずす

# 効果音を制御するスクリプトを作成
- [Player]の[Inspector]から[Add Component]>[New Script]で新しいスクリプト作成
- スクリプトの名前を[SEControl]
- SEControlをダブルクリックして、MonoDevelopで開く
- 以下の配列をクラス内に定義
```
	public AudioClip[] seLists;
```
- Unityに戻る
- 鳴らしたい効果音の種類だけ、seListsの数を設定
- 鳴らしたい効果音をseListsのElementsに設定

# 好きな音を鳴らす
## 効果音の並びを定義
- [SEControl]スクリプトを開く
- 以下で、効果音の種類を決める
```
	// 効果音のリスト。この並びでseListsに設定
	public enum SELIST {
		SE_SHOT,	// 0
		SE_DAMAGE,	// 1
	};
```
- Update()は削除してよい
- 効果音を鳴らすためのコンポーネント AudioSource を定義
```
	AudioSource source;
```
- Start()時に、AudioSourceのインスタンスを取得する
```
	void Start() {
		source = GetComponent<AudioSource> ();
	}
```


# 効果音を鳴らす関数を定義する
```
	/** 効果音を鳴らす*/
	public void SEPlay(SELIST se) {
		source.PlayOneShot (seLists [(int)se]);
	}
```


# Playerに新しいスクリプトを作成して、鳴らす
- [Player]を選択
- [Inspector]ビューの[Add Component]>[New Script]
- スクリプト名を[Player]などにして、ダブルクリックしてMonoDevelopで開く
- 以下のコードを Update に作成
```
	// Update is called once per frame
	void Update () {
		if (Input.GetKeyDown (KeyCode.A)) {
			SendMessage ("SEPlay", SEControl.SELIST.SE_SHOT);
		}
		if (Input.GetKeyDown (KeyCode.B)) {
			SendMessage ("SEPlay", SEControl.SELIST.SE_DAMAGE);
		}
	}
```
- 以上で、Aを押せば1つ目の効果音が鳴り、Bを押せば2つ目の効果音が鳴る


# 使い方
- SEControlスクリプトに該当するコードを、音を鳴らすキャラクターごとに用意する
- SEControlスクリプトは個別に用意しなくても、同様の変数や再生メソッドをキャラクターを制御するスクリプトに入れてもよい
- SEPlayメソッドを外部から呼ぶ必要がなければ、関数化せずに、直接source.PlayOneShotを呼び出してもよい


# AudioSourceは1つで複数の効果音を鳴らせる！


---

# 完成例コード
## SEControl.cs
```
using UnityEngine;
using System.Collections;

public class SEControl : MonoBehaviour {
	public AudioClip[] seLists;
	AudioSource source;

	// 効果音のリスト。この並びでseListsに設定
	public enum SELIST {
		SE_SHOT,	// 0
		SE_DAMAGE,	// 1
	};

	void Start() {
		source = GetComponent<AudioSource> ();
	}

	/** 効果音を鳴らす*/
	public void SEPlay(SELIST se) {
		source.PlayOneShot (seLists [(int)se]);
	}
}
```

## Player.cs
```
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour {

	// Update is called once per frame
	void Update () {
		if (Input.GetKeyDown (KeyCode.A)) {
			SendMessage ("SEPlay", SEControl.SELIST.SE_SHOT);
		}
		if (Input.GetKeyDown (KeyCode.B)) {
			SendMessage ("SEPlay", SEControl.SELIST.SE_DAMAGE);
		}
	}
}
```
