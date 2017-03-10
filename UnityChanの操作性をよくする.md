# プロジェクトの作成
まずは、作業をするための新規プロジェクトを作成してください。

- UNITY-CHAN! 公式サイトにいって、以下をダウンロードする
  - http://unity-chan.com/
  - [DATA DOWNLOAD]を押す
  - 規約を確認したら[ユニティちゃんライセンスに同意しました。]にチェックを入れて、[データをダウンロードする]をクリック
  - [ユニティちゃん 3Dモデルデータ]をクリック
  - [Download ver1.2]をクリック
  - [ファイルを保存する]などを選んで、ダウンロードする
  - ダウンロードした[UnityChan_1_2.unitypackage]をドラッグして、Unityの[Project]ビューにドロップ
  - [Import]する
  - UNITY-CHANの公式サイトに戻って、[ユニティちゃんスクリプト（Unity 5 修正パッチ）]を選択して、[Download ver1.2.1]をクリック
  - [ファイルを保存する]などを選んで、ダウンロードする
  - ダウンロードした[UnityChanScript_ver1.2.1_Unity5only.unitypackage]をドラッグして、Unityの[Project]ビューにドロップ
  - [Import]する

以上で、プロジェクトの準備が完了です。


# 動作を確認する
- [Project]ビューから、[UnityChan]>[Scenes]フォルダーを開く
- [Locomotion]をダブルクリック
- シーンは保存しなくてよい

開始して、矢印キーで移動、スペースキーでジャンプさせてみましょう。操作をしながら、改良したい点をまとめます。


# 改良したい項目
- ジャンプを右の[Ctrl]キーにも割り当てる
- ジャンプした時のカメラ移動を調整
- インターフェースを消す
- Jump Powerを5などにしてジャンプさせると、着地前にアニメが終わって、空中で走り出してしまうのを直す
- 着地アニメでは移動を減速させる(可能なら砂埃を出す)
- ジャンプはボタンを押す長さで高さを調節する
- その場で回転する時に、足踏みさせる

# ジャンプを右の[Ctrl]キーに割り当てる
これは簡単です。

- Unityの[Edit]>[Project Settings]>[Input]を選択
- [Inspector]ビューから[Axes]>[Jump]を開く
- [Alt Positive Button]の欄に「right ctrl」と入力

以上で、もうひとつのジャンプキーとして、右の[Ctrl]キーが設定されました。これで左手で矢印キーを操作する場合、小指でジャンプが押せるでしょう。


# Unityちゃんプレハブを複製する
ここから、いろいろと手を加えていきます。元のUnityちゃんに戻せるように、現在のUnityちゃんを複製して、新しいプレハブを作って、そちらを改造していきましょう。

- [Hierarchy]ビューから[unitychan_dynamic_locomotion]を右クリックして、[Duplication]を選択
- 新しくできた[unitychan_dynamic_locomotion]の名前を、[unitychan_kai]にする
- [Hierarchy]ビューの[unitychan_kai]をドラッグして、[Project]ビューの[UnityChan]>[Prefabs]フォルダー内にドロップする
- [Hierarchy]ビューから[unitychan_dynamic_locomotion]を削除


# ジャンプしたときのカメラ位置の調整
ジャンプしたときのカメラ位置が、デフォルトではユニティちゃんに寄りますが、引いてくれた方が自然です。ジャンプ時のカメラの位置は以下で確認できます。

- [Hierarchy]ビューから[unitychan_dynamic_locomotion]の左の三角をクリックして開く
- [JumpPos]が、ジャンプしたときのカメラの位置

これを調整します。まずはカメラの位置のあたりをつけます。

- Unityを実行する
- [CamPos]の座標を移動させて、ジャンプ時のカメラ位置としてよさそうな座標と回転を設定
- 位置が決まったら、[Inspector]ビューから[Transform]の歯車アイコンをクリックして[Copy Component]を選択
- 実行を停止
- [Hierarchy]ビューから[JumpPos]を選択
- [Inspector]ビューの[Transform]の歯車アイコンをクリックして、[Past Component Values]を選択

以上で、ジャンプ時のカメラの位置が修正できます。実行して確認して、必要であれば微調整をして仕上げてください。
停止時のカメラ位置は[CamPos]です。こちらも少し離した方がよいかも知れませんので、好みに合わせて調整しましょう。


# インターフェースを消す
基本操作以外の機能は、いったんはずします。スクリプトを変更しますが、元のスクリプトは残しておきたいので、新しいスクリプトを作成して、そこに今のスクリプトを移植します。

- [Project]ビューの[UnityChan]>[Scripts]フォルダーを開く
- [Scripts]フォルダーを右クリックして、[Create]>[C# Script]を選択
- スクリプト名を「UnityChanCharacterController」にする
- 作成した[UnityChanCharacterController]をドラッグして、[Hierarchy]ビューの[unitychan_kai]にドロップ
- [UnityChanCharacterController]をダブルクリックして、エディターで開く
- [UnityChanControlScriptWithRgidBody]もエディターで開く
- [UnityChanControlScriptWithRgidBody]をすべてコピーして、[UnityChanCharacterController]の内容を削除してから貼り付ける
- [UnityChanCharacterController]ファイルのクラス名を[UnityChanCharacterController]にする
- [Unity]に切り替える
- [Hierarchy]ビューから[unitychan_kai]を選択
- [Inspector]ビューの[Unity Chan Control Script With Rigid Body(Script)]と[Unity Chan Character Controller(Script)]のパラメータを比較して、違う部分を後者に反映させる
- [Inspector]ビューの[Unity Chan Control Script With Rigid Body(Script)]の歯車アイコンをクリックして、[Remove Component]を選択してコンポーネントを削除

以上で、スクリプトを分けました。Unityを実行して、今まで通りに動作すればOKです。


## GUIなどの削除
メニュー画面を削除します。

- [UnityChanCharacterController]をエディターで開く
- OnGUI()関数を削除する
  - これで、解説などが表示されなくなります。
- [UnityChanCharacterController]と同様の手順で、[FaceUpdate]スクリプトから、[FaceUpdateKai]スクリプトを複製して、パラメータを移す
  - Unityに戻ってから、[Inspector]でパラメータを移すのを忘れずに
- [FaceUpdateKai]の[OnGUI]関数を削除する
- [UnityChanCharacterController]と同様の手順で、[RandomWind]スクリプトから、[RandomWindKai]スクリプトを複製して、パラメータを移す
  - Unityに戻ってから、[Inspector]でパラメータを移すのを忘れずに
- [RandomWindKai]の[OnGUI]関数を削除する


# ジャンプの方針
このスクリプトの難問は、ジャンプアニメが動きと連動していないことと、動きの処理にRigidbodyが使われていることです。地面を走り回るタイプのキャラクターではCharacterControllerを利用した方が便利です。CharacterControllerを使うと、登れる傾斜の角度、登れる段差の高さ、着地しているかどうかの判定など、Rigidbodyでは細かく制御ができない項目を扱うことができます。

以上から、方針を立てます。

- Rigidbodyを外して、CharacterControllerに変更
- ジャンプ処理を以下のように分解する
  - かがみ中
    - ジャンプボタンを押して、かがむアニメの間。移動はそのままにして、ジャンプ加速はここではしない
    - かがみアニメが終わったらジャンプ上昇中に切り替えて、Yの初速を設定(ジャンプ時に足元に地面がなくても、ジャンプ可能にしておく)
  - ジャンプ上昇中
    - ジャンプ開始後、一定時間の間、ジャンプボタンを監視。押しっぱなしであれば重力加速度をキャンセル
    - アニメは、飛び上がるモーションをまずは再生して、再生が終わったら最高点のアニメをループさせる
    - Y速度が下降に切り替わったら、ジャンプ下降中に移行
  - ジャンプ下降中
    - 下降に移行するアニメを再生して、それが終わっても下降が続く場合は最後の方のアニメをループ再生
    - 着地していたら、着地中に切り替える
  - 着地中
    - 着地のアニメーションをワンショットで再生
    - X-Y速度は減速させる
    - 土ぼこりのパーティクルを足元に発生
    - アニメの再生が終わったら、Idleに切り替える
    - 地面がなくなったら、ジャンプ降下中に切り替える

以上により、やりたいことの以下はすべて解消されるはずです。

- ジャンプはボタンを押す長さで高さを調節する
- Jump Powerを5などにしてジャンプさせると、着地前にアニメが終わって、空中で走り出してしまうのを直す
- 着地アニメでは移動を減速させて、足元に砂埃を出す


# ジャンプ処理を分割する
## アニメのフレーム数を確認
Unityちゃんアセットには、4種類のジャンプモーションが用意されています。次の方法で確認できますのでモーションを見てみましょう。

- [Project]ビューから[UnityChan]>[Animations]フォルダーを開く
- [unitychan_JUMP00]を選択
- [Inspector]ビューの上に表示される[Animations]をクリック
- [Project]ビューから[UnityChan]>[Models]フォルダーを開く
- [unitycha]モデルをドラッグして、[Inspector]ビューの下のアニメーション欄にドロップ

以上で、[Inspector]ビューの下でアニメーションを確認できるようになります。再生ボタンを押してみましょう。再生欄が小さい場合は、二重線のある灰色の場所をドラッグして、上に広げてください。

同様に、[unitychan_JUMP00B][unitychan_JUMP01][unitychan_JUMP01B]も確認してください。

今回は、座標の変更はUnityちゃん自身を動かすことで実現しますので、[unitychan_JUMP00B]が最適です。このモーションを
ベースにアニメを組み立てます。[Project]ビューから[unitychan_JUMP00B]を選択して、[Inspector]ビューをみてください。[Clips]という欄があり、ここに[JUMP00B]というのが登録されています。ここに、必要とするモーションを追加していきます。

- [Clips]の右下の[+]を押す
- [Clips]の下の[Take 001]を「JUMP UP」に変更。ジャンプの上昇アニメにする
- その下の[Length]と書かれている下のスライドバーを移動させて、上昇でループさせたいモーションの開始位置を決める
  - Start=1, End=20 ぐらいがよさそう
- [Inspector]ビューの下の[Apply]を押す

以上がアニメの切り分け作業です。上記を繰り返して、以下を設定します。
- Clipを追加して、名前を[JUMP UP LOOP]に変更。ジャンプの上昇アニメ後に、上昇を継続する際のループアニメにする
  - Start=20, End=21にする
- Clipを追加して、名前を[JUMP FALL]に変更。ジャンプの下降アニメ
  - Start=21, End=33にする
- Clipを追加して、名前を[JUMP FALL LOOP]に変更。ジャンプの下降アニメ後に、下降を継続する際のループアニメにする
  - Start=33, End=34にする
- Clipを追加して、名前を[JUMP ON GROUND]に変更。着地アニメ
  - Start=34, End=56にする

以上で、[Inspector]ビューの[UnityChan]>[Animations]フォルダー内の[unitychan_JUMP00B]に以下のアニメーションが作成されます。
- JUMP FALL
- JUMP FALL LOOP
- JUMP ON GROUND
- JUMP UP
- JUMP UP LOOP
- JUMP00B

# Animatorを修正する
アニメーションができたので、ジャンプに関するアニメーションの管理を目的に合わせて修正します。既存の[UnityChanLocomotions]を複製した[UnityChanLocomotionsKai]を用意して、そちらに変更を適用していきましょう。

- [Project]ビューから[UnityChan]>[Animators]フォルダーを開く
- [UnityChanLocomotions]を右クリックして、[Show in Explorer]を選択
- Explorerが開いたら、[UnityChanLocomotions.controller]をコピー＆ペーストして複製して、複製したファイル名を「UnityChanLocomotionsKai.controller」に変更する
- Unityに切り替える
- [UnityChanLocomotionsKai]が増えるので、ダブルクリックする
- [Animator]ウィンドウが表示されていなかったら、[Window]>[Animator]を選択して表示する

## 現状の確認
 現在のジャンプとの切り替えは以下のようになっています。

- [Conditions]の[Jump]がtrueの時、ジャンプに切り替わる
- [Has Exit Time]にチェックが入っているので、ジャンプアニメが終わったら、そのまま[Locomotion]状態に切り替わる

これをやりたい内容に合うように、パラメーター、アニメーション、トランジションを設定していきます。

## パラメーターの修正
追加したいパラメーターは以下の通りです。

- float Y速度(上昇から下降に切り替える際に利用)
- bool IsGrounded(下降からLocomotionに切り替えるのに利用)

追加します。

- [Animator]ウィンドウの左上の[Parameters]をクリック
- [+]をクリックして、[Float]を選択して、「VelocityY」という名前にする
- [+]をクリックして、[Bool]を選択して、「IsGrounded]という名前にする

Jumpはトリガーに変更します。

- [Jump]を右クリックして[Delete]を選択
- [+]をクリックして、[Trigger]を選択して、「Jump」にする

## 状態の追加
先に作成したジャンプアニメを状態として Animator に追加します。

- [Project]ビューから[UnityChan]>[Animations]フォルダーを開く
- [unitychan_JUMP00B]の左の三角をクリックして開く
- [JUMP FALL][JUMP FALL LOOP][JUMP ON GROUND][JUMP UP][JUMP UP LOOP]を選択して、ドラッグして、[Animator]ビューにドロップして、Animatorに追加する
- 以下のように配置する
![](https://github.com/tanakaedu/dat161-aki/blob/master/unitychanmove/img00.png)

## トランジションを作成する
アニメーションを切り替えるためのトランジション(Transition)を作成します。まずは、ジャンプ開始のトランジションを作成します。

- [Locomotion]を右クリックして、[Make Transition]を選択
- [JUMP UP]をクリックすると、線で結ばれて、トランジションが作成される
- 作成したトランジションをクリックして選択
- [Inspector]ビューから以下を設定
  - [Has Exit Time]のチェックをはずす
  - [Conditions]欄の[+]を押す
  - 選択肢をクリックして[Jump]を選択

以上で、Jumpパラメーターが設定されたら、[JUMP UP]にアニメが移行するようになります。同様の手順で、以下のトランジションも作成してください。

- [Idle]から[JUMP UP]
- [WalkBack]から[JUMP UP]

JUMPへのトランジションが不要になったので、以下で削除してください。

- [Locomotion]から[JUMP]に伸びているトランジションをクリックして選択
- [Delete]キーを押す
- 確認画面が出るので、[Delete]を選択

同様に、[JUMP]から[Locomotion]に伸びているトランジションも削除してください。

[JUMP UP]から[JUMP UP LOOP]への切り替えは、アニメが完了したら自動的に切り替えます。

- [JUMP UP]を右クリックして、[Make Transition]を選択
- [JUMP UP LOOP]をクリックして、トランジションを設定

以上で、アニメーションが終わったら自動的に[JUMP UP LOOP]に切り替わります。

[JUMP UP]と[JUMP UP LOOP]の両方から、[JUMP FALL]へのトランジションを作成します。切り替えタイミングは、VelocityYが-0.1未満になったらにします。

- [JUMP UP]を右クリックして、[Make Transition]を選択
- [JUMP FALL]をクリックして、トランジションを設定
- 作成したトランジションをクリックして選択
- [Inspector]ビューから以下を設定
  - [Has Exit Time]のチェックをはずす
  - [Settings]の左の三角をクリックして開く
  - [Transition Duration]を[0.1]にする
  - [Conditions]欄の[+]を押す
  - 選択肢をクリックして[VelocityY]を選択
  - [Greater]をクリックして、[Less]にする
  - 右の値を[-0.1]にする

上記と同じトランジションを、[JUMP UP LOOP]から[JUMP FALL]にも設定します。

[JUMP FALL]から[JUMP FALL LOOP]へのトランジションを作成します。アニメが終了したら自動的に移行するので、以下でトランジションを作成すればOKです。

- [JUMP FALL]を右クリックして、[Make Transition]を選択
- [JUMP FALL LOOP]をクリックして、トランジションを設定

[JUMP FALL]と[JUMP FALL LOOP]から、[JUMP ON GROUND]へのトランジションを作成します。切り替えタイミングは、IsGroundedがtrueになったらです。

- [JUMP FALL]を右クリックして、[Make Transition]を選択
- [JUMP ON GROUND]をクリックして、トランジションを設定
- 作成したトランジションをクリックして選択
- [Inspector]ビューから以下を設定
  - [Has Exit Time]のチェックをはずす
  - [Settings]の左の三角をクリックして開く
  - [Transition Duration]を[0.1]にする
  - [Conditions]欄の[+]を押す
  - 選択肢をクリックして[IsGrounded]を選択

以上と同様に、[JUMP FALL LOOP]から[JUMP ON GROUND]へのトランジションを作成してください。

最後に、[JUMP ON GROUND]から[Locomotion]への移行を設定します。これは、アニメが終了したら自動的に切り替わればよいので、以下でOKです。

- [JUMP ON GROUND]を右クリックして、[Make Transition]を選択
- [Locomotion]をクリックして、トランジションを設定

以下のようなAnimatorになっていれば完了です。

![](https://github.com/tanakaedu/dat161-aki/blob/master/unitychanmove/img01.png)

## アニメーターを切り替える
Unityちゃんのアニメーターを新しいものに差し替えます。

- [Hierarchy]ビューから[unitychan_kai]を選択
- [Inspector]ビューの[Animator]欄の[Controller]の右の◎をクリック
- [UnityChanLocomotionKai]をダブルクリック

以上で切り替わりました。実行して、ジャンプしてみてください。動きが変わります。ただ、まだまともに動作しません。高くジャンプしませんし、着地してもジャンプモーションのままです。まだ、スクリプトが対応していないからです。これを対応させていきます。


# ジャンプの上昇を開始する
適切なモーションになったらY速度を設定します。そのためのイベント[JumpStart]を作成します。

- [Project]ビューの[UnityChan]>[Animations]フォルダーを開く
- [unitychan_JUMP00B]をクリック
- [Inspector]ビューの[Clips]欄から[JUMP UP]を選択
- [Inspector]ビューの一番下のアニメーションが表示されている場所の再生ボタンの右側を操作して、上昇を始めたいフレームまで赤い線を移動(Frame11のあたり)
- [Inspector」ビューを下にスクロールさせて[Events]欄を表示させて、左の三角をクリックして開く
- 短冊のようなボタンをクリック
- Function欄に「JumpStart」と入力して[Enter]キーを押す
- [Inspector]ビューの下のほうの[Apply]を押す

以上で、11フレーム目になったら[JumpStart]というイベントが発生するので、Unityちゃんのスクリプトに同名の関数を作成して、そこでYの速度設定を行います。
https://docs.unity3d.com/ja/current/Manual/animeditor-AnimationEvents.html


# UnityChanの移動スクリプトを変更する
ここから大手術が始まります。Unityちゃんの動作をRigidbodyから、CharacterControllerに変更して、ジャンプ制御をまるまる入れ替えます。

## RigidbodyをCharacterControllerに変更
Rigidbodyでの動作をCharacterControllerに変更します。また、FixedUpdateで処理するとジャンプキーを取りこぼす可能性があるので、その対象もします。

- [Project]ビューから[UnityChan]>[Scripts]フォルダーを開く
- [UnityChanCharacterController]をダブルクリックしてエディターで開く
- 以下の通り修正
```
//
// Mecanimのアニメーションデータが、原点で移動しない場合の Rigidbody付きコントローラ
// サンプル
// 2014/03/13 N.Kobyasahi
// 2015/03/11 Revised for Unity5 (only)
//
// ----------------------------------------
//
// 2017/03/07 オリジナルから改変。キャラクターの制御を CharacterController に変更 YuTanaka@AmuseOne Inc.
//
// @license “Unity-Chan” license
//
using UnityEngine;
using System.Collections;

namespace UnityChan
{
    // 必要なコンポーネントの列記
    [RequireComponent(typeof(Animator))]
    [RequireComponent(typeof(CharacterController))]

    public class UnityChanCharacterController: MonoBehaviour
    {

        public float animSpeed = 1.5f;				// アニメーション再生速度設定
        public float lookSmoother = 3.0f;           // a smoothing setting for camera motion

        // 以下キャラクターコントローラ用パラメタ
        // 前進速度
        public float forwardSpeed = 5.0f;
        // 後退速度
        public float backwardSpeed = 2.0f;
        // 旋回速度
        public float rotateSpeed = 2.0f;
        // ジャンプ威力
        public float jumpPower = 4.0f;
        // ジャンプが押された
        private bool isJumpDown = false;

        // キャラクターコントローラ
        private CharacterController controller;
        // Y速度
        [SerializeField]
        private float velocityY;
        // キャラクターコントローラの移動量
        private Vector3 velocity;
        private Animator anim;							// キャラにアタッチされるアニメーターへの参照
        private AnimatorStateInfo currentBaseState;			// base layerで使われる、アニメーターの現在の状態の参照

        private GameObject cameraObject;	// メインカメラへの参照

        // アニメーター各ステートへの参照
        //static int idleState = Animator.StringToHash ("Base Layer.Idle");
        //static int locoState = Animator.StringToHash ("Base Layer.Locomotion");
        static int jumpUpState = Animator.StringToHash("Base Layer.JUMP UP");
        static int jumpUpLoopState = Animator.StringToHash("Base Layer.JUMP UP LOOP");
        static int jumpFallState = Animator.StringToHash("Base Layer.JUMP FALL");
        static int jumpFallLoopState = Animator.StringToHash("Base Layer.JUMP FALL LOOP");
        static int jumpOnGroundState = Animator.StringToHash("Base Layer.JUMP ON GROUND");
        //static int restState = Animator.StringToHash ("Base Layer.Rest");

        // 初期化
        void Start ()
        {
            // Animatorコンポーネントを取得する
            anim = GetComponent<Animator> ();
            // CharacterControllerを取得
            controller = GetComponent<CharacterController>();
            //メインカメラを取得する
            cameraObject = Camera.main.gameObject;
        }

        // FixedUpdateだとジャンプボタンを取り逃す可能性があるので、ここで取得しておく
        void Update() {
            if (Input.GetButtonDown("Jump")) {
                isJumpDown = true;
            }
        }

        // 移動は固定速度にしたいので、FixedUpdateで処理する
        void FixedUpdate()
        {
            float h = Input.GetAxis("Horizontal");              // 入力デバイスの水平軸をhで定義
            float v = Input.GetAxis("Vertical");                // 入力デバイスの垂直軸をvで定義
            anim.SetFloat("Speed", v);                          // Animator側で設定している"Speed"パラメタにvを渡す
            anim.SetFloat("Direction", h);                      // Animator側で設定している"Direction"パラメタにhを渡す
            anim.speed = animSpeed;                             // Animatorのモーション再生速度に animSpeedを設定する
            currentBaseState = anim.GetCurrentAnimatorStateInfo(0);    // 参照用のステート変数にBase Layer (0)の現在のステートを設定する

            // 以下、キャラクターの移動処理
            velocity = new Vector3(0, 0, v);           // 上下のキー入力からZ軸方向の移動量を取得
            transform.Rotate(0, h * rotateSpeed, 0);    // 左右のキー入力でキャラクタをY軸で旋回させる
            // キャラクターのローカル空間での方向に変換
            velocity = transform.TransformDirection(velocity);
            //以下のvの閾値は、Mecanim側のトランジションと一緒に調整する
            if (v > 0.1) {
                velocity *= forwardSpeed;       // 移動速度を掛ける
            } else if (v < -0.1) {
                velocity *= backwardSpeed;  // 移動速度を掛ける
            }

            // 着地中処理
            anim.SetBool("IsGrounded", controller.isGrounded);  // 着地フラグを設定
            if (controller.isGrounded)
            {
                // Y速度をリセット
                velocityY = Mathf.Max(0f, velocityY);
                // ジャンプチェック
                if (isJumpDown)
                {
                    // フラグをリセット
                    isJumpDown = false;
                    // jumpUpアニメ以外のときに、アニメ可能
                    if (currentBaseState.fullPathHash != jumpUpState)
                    {
                        anim.SetTrigger("Jump");
                    }
                }
            }

            // Y速度をアニメに渡す(重力加速前の値)
            anim.SetFloat("VelocityY", velocityY);

            // 重力加速
            velocityY += Physics.gravity.y * Time.fixedDeltaTime;

            // 移動実行
            velocity.y = velocityY;
            controller.Move(velocity * Time.fixedDeltaTime);

            // JUMP中の処理
            // 現在のベースレイヤーがjumpStateの時
            if (
                    (currentBaseState.fullPathHash == jumpUpState)
                || (currentBaseState.fullPathHash == jumpUpLoopState)
                || (currentBaseState.fullPathHash == jumpFallState)
                || (currentBaseState.fullPathHash == jumpFallLoopState))
            {
                cameraObject.SendMessage("setCameraPositionJumpView");  // ジャンプ中のカメラに変更
            }
        }

        /*
        void OnGUI ()
        {
            GUI.Box (new Rect (Screen.width - 260, 10, 250, 150), "Interaction");
            GUI.Label (new Rect (Screen.width - 245, 30, 250, 30), "Up/Down Arrow : Go Forwald/Go Back");
            GUI.Label (new Rect (Screen.width - 245, 50, 250, 30), "Left/Right Arrow : Turn Left/Turn Right");
            GUI.Label (new Rect (Screen.width - 245, 70, 250, 30), "Hit Space key while Running : Jump");
            GUI.Label (new Rect (Screen.width - 245, 90, 250, 30), "Hit Spase key while Stopping : Rest");
            GUI.Label (new Rect (Screen.width - 245, 110, 250, 30), "Left Control : Front Camera");
            GUI.Label (new Rect (Screen.width - 245, 130, 250, 30), "Alt : LookAt Camera");
        }
        */

        /** アニメーションから呼ばれるジャンプイベント*/
        public void JumpStart()
        {
            velocityY = jumpPower;
        }
    }
}
```
- 以上できたら、Unityに切り替える
- [Inspector]ビューの[Unity Chan Character Controller]欄の右にある歯車を押して[Reset]を選択して、初期値に戻す

unitychan_kai のコンポーネントを調整します。unitychan_kai を選択した状態で、以下を操作します。

- [Inspector]ビューの[Rigidbody]の歯車を押して[Remove Component]を選択して、Rigidbodyを削除
- 同様にして、[Capsule Collider]を削除
- [Inspector]ビューの[Add Component]をクリックして、[Physics]>[Character Controller]を選択
- [Scene]ビューをｊ表示
- [Inspector]ビューの[Character Controller]欄の[Center]の[Y]と、[Radius]、[Height]を、Unityちゃんにフィットするように調整する
  - [Center][Y] = 0.75
  - [Radius] = 0.16
  - [Height] = 1.32
    - Heightが微妙な値なのは、接触時の余白を持たせるための[Skin Width]の[0.08]の分、浮いて見えるのを修正するため


# 着地アニメでは移動を減速させる
細かい調整に入ります。着地した時はアニメ的にはしゃがみますが、そのままの速度なので少々不自然です。そこで、アニメがjumpOnGroundの時には、移動速度を決まった速度で減速させましょう。あわせて、パーティクルを足元に出現させるようにします。

- UnityChanCharacterControllerスクリプトをエディターで開く
- 以下の変数を定義
```
        // ONGROUND_BREAK_UNIT後の減速割合
        public float ONGROUND_BREAK = 0.95f;
        // 減速割合の単位フレーム数
        public float ONGROUND_BREAK_UNIT = 60f;
        // 煙プレハブ
        public GameObject prefKemuri = null;
```
- FixedUpdate()内の移動処理で[// 以下、キャラクターの移動処理]というコメントの行を探して、以下のようにifで囲む
```
            // 着地以外は普通に動かす
            if (currentBaseState.fullPathHash != jumpOnGroundState) {
                // 以下、キャラクターの移動処理
                velocity = new Vector3 (0, 0, v);           // 上下のキー入力からZ軸方向の移動量を取得
                transform.Rotate(0, h * rotateSpeed, 0);    // 左右のキー入力でキャラクタをY軸で旋回させる
                // キャラクターのローカル空間での方向に変換
                velocity = transform.TransformDirection (velocity);
                //以下のvの閾値は、Mecanim側のトランジションと一緒に調整する
                if (v > 0.1) {
                    velocity *= forwardSpeed;		// 移動速度を掛ける
                } else if (v < -0.1) {
                    velocity *= backwardSpeed;	// 移動速度を掛ける
                }
            } else {
                // 着地時は減速
                Vector3 newvel = velocity * (1f-((1f-ONGROUND_BREAK) * ONGROUND_BREAK_UNIT * Time.fixedDeltaTime));
                velocity = newvel;
            }
```

## 土煙を出現させる
付属のパーティクルシステムのSmokeを改造して、土煙にします。

- [Assets]>[Import Package]>[ParticleSystems]を選択
- 一度[None]を押してから、以下をチェック
  - Standard Assets
    - ParticleSystems
      - Materials
        - ParticleSmokeBlack.mat
      - Prefabs
        - Smoke.prefab
      - Scripts
        - ParticleSystemMultiplier.cs
      - Textures
        - ParticleCloudBlack.png
    - Utility
      - ParticleSystemDestroyer.cs
- [Import]する

以上で読み込み完了です。

## 煙を調整する
- [Projects]フォルダーから[Standard Assets]>[ParticleSystems]>[Prefabs]フォルダーを開く
- [Smoke]プレハブをドラッグして、シーンにドロップする
- [Scene]ビューでアニメを見ながら、[Inspector]ビューで動作を調整する
  - [Duration]を[0.75]
  - [Looping]のチェックをはずす
  - [Start Lifetime]を、[1]と[2]
  - [Start Size]を、[0.2]と[1]
  - [Emission]を開いて、[Rate]を[60]
  - [Bursts]の[+]を押して欄を増やして、[Time]は「0.00」、[Min]と[Max]をどちらも[10]にする
  - [Velocity over Lifetime]は不要なので、チェックをはずす
  - [Particle System Destroyer]の[Min Duration]を[3]、[Max Duration]を[4]
- 仕上がったら、[Inspector」ビューの[Accept]を押して、プレハブに反映させて、[Hierarchy]ビューからSmokeを消す

## パーティクルを発生させる
左足と、右足をあらわすゲームオブジェクトに、煙を発生させるスクリプトを追加します。

- [Hierarchy]ビューから、[unitychan_kai]>[Character1_Reference]>[Character1_Hips]>[Character1_LeftUpLeg]>[Character1_LeftFoot]の順番に階層を開く
- [Character1_LeftToeBase]を選択
- [Inspector]ビューの[Add Component]から、[New Script]を選択して、名前を[SmokeEmitter]にする
- [SmokeEmitter]スクリプトをドラッグして、[Project]ビューの[UnityChan]>[Scripts]フォルダーにドロップ
- [SmokeEmitter]スクリプトをダブルクリックして、エディターで開く
- 以下のコードにする
```
using UnityEngine;
using System.Collections;

public class SmokeEmitter : MonoBehaviour {
　　　　public GameObject prefSmoke;

　　　　void EmitSmoke() {
　　　　　　　　// 煙を生成
　　　　　　　　GameObject go = Instantiate (prefSmoke, transform.position, Quaternion.identity) as GameObject;
　　　　　　　　// このオブジェクトを親に設定
　　　　　　　　go.transform.parent = transform;
　　　　}
}
```
- 上書き保存して、Unityに切り替える
- [Hierarchy]ビューから[Character1_LeftToeBase]を選択
- [Project]ビューから[Standard Assets]>[ParticleSystems]>[Prefabs]フォルダーを開く
- [Smoke]プレハブをドラッグして、[Inspector]ビューの[Pref Smoke]欄にドロップ

以上で、左足への土煙の設定が完了です。同様に右足に設定します。

- [Hierarchy]ビューから、[unitychan_kai]>[Character1_Reference]>[Character1_Hips]>[Character1_RightUpLeg]>[Character1_RightFoot]の順番に階層を開く
- [Project]ビューの[UnityChan]>[Scripts]フォルダーを開く
- [SmokeEmitter]スクリプトをドラッグして、[Hierarchy]ビューの[Character1_RightToeBase]にドロップ
- [Hierarchy]ビューから[Character1_RightToeBase]を選択
- [Project]ビューから[Standard Assets]>[ParticleSystems]>[Prefabs]フォルダーを開く
- [Smoke]プレハブをドラッグして、[Inspector]ビューの[Pref Smoke]欄にドロップ

以上で土煙の設定は完了です。あとは、Unityちゃんのコントローラーに上記のスクリプトを発動させる機能を追加します。

- [Project]ビューから、[UnityChan]>[Scripts]フォルダーを開く
- [UnityChanControlScriptKai]をダブルクリックしてエディターで開く
- Update関数内の6行目付近の「currentBaseState = anim.GetCurrentAnimatorStateInfo (0);」という行の上に、以下の１行を追加
```
　　　　　　　　　　　　AnimatorStateInfo lastAnim = currentBaseState;		// 前回のアニメを記録
```
- 「if (controller.isGrounded) {」というif文を探して、直下の行に以下のif文を追加
```
　　　　　　　　　　　　　　　　// 着地アニメに切り替わったタイミングのとき、煙を発生させる
　　　　　　　　　　　　　　　　if (    (currentBaseState.fullPathHash == jumpOnGroundState)
　　　　　　　　　　　　　　　　　　　　&&  (lastAnim.fullPathHash != jumpOnGroundState)) {
　　　　　　　　　　　　　　　　　　　　BroadcastMessage ("EmitSmoke");
　　　　　　　　　　　　　　　　}
```
- 以上、できたら保存をして、Unityに切り替えて実行してください。着地すると足元から土煙が発生します。


# ジャンプはボタンを押す長さで高さを調節する
- [Project]ビューから[UnityChan]>[Scripts]フォルダーを開く
- [UnityChanControlScriptKai]をダブルクリックして、エディターで開く
- 以下の変数を定義する。31行目付近の、 jumpPower の定義の下あたり
```
　　　　　　　　// ジャンプの有効秒数
　　　　　　　　public float jumpLongTime = 0.6f;
　　　　　　　　// ジャンプ開始時間
　　　　　　　　private float jumpStartTime;
```
- 125行目付近の「velocityY += Physics.gravity.y*Time.deltaTime;」という行を探して、その行を消して、以下に差し替える
```
　　　　　　　　　　　　// 重力加速(ジャンプ後、一定時間以内にジャンプボタンが押しっぱなしのときは無効
　　　　　　　　　　　　if (	!Input.GetButton("Jump")
　　　　　　　　　　　　　　　　||	(Time.time >= (jumpStartTime+jumpLongTime)))
　　　　　　　　　　　　{
　　　　　　　　　　　　　　　　velocityY += Physics.gravity.y*Time.fixedDeltaTime;

　　　　　　　　　　　　　　　　if (!Input.GetButton ("Jump")) {
　　　　　　　　　　　　　　　　　　　　// ジャンプボタンが押されていない場合は、ジャンプ時間をリセット
　　　　　　　　　　　　　　　　　　　　jumpStartTime = -jumpLongTime;
　　　　　　　　　　　　　　　　}
　　　　　　　　　　　　}
```
- [Update()]メソッド内の[// ジャンプチェック]というコメントを探して、そのif文の中に時間の設定のコードを追加
```cs
                // ジャンプチェック
                if (Input.GetButtonDown("Jump"))
                {
                    // ジャンプトリガーの時間を設定
                    jumpStartTime = Time.time;

                    // jumpUpアニメ以外のときに、アニメ可能
```

以上で完了です。 Jump Power で、ジャンプの初速の変更、 Jump Long Time で、ジャンプボタンが有効な秒数を設定して、ジャンプの操作性が調整できます。

# その場での回転時に足踏みさせる(2017/3/9追記)
それ用のアニメはないので、とりあえずそれっぽく見えるように歩きアニメを再生することにします。

方法としては、回転の入力があって、前後の移動がない場合、アニメの速度に小さな値を設定します。

- アニメに設定する値を定義する rotateWalkSpeed を用意。「// ジャンプ威力」のコメントを探して、その直前あたりに以下の定義を追加
```cs
        // その場で回転する時の足踏み速度
        public float rotateWalkSpeed = 0.15f;
```
- FixedUpdate()メソッドの最初の方、[float v = Input.GetAxis("Vertical");]と[anim.speed = animSpeed;]の間を、以下のように修正
```cs
        void FixedUpdate()
        {
            float h = Input.GetAxis("Horizontal");              // 入力デバイスの水平軸をhで定義
            float v = Input.GetAxis("Vertical");                // 入力デバイスの垂直軸をvで定義
            anim.SetFloat("Direction", h);                      // Animator側で設定している"Direction"パラメタにhを渡す
            // 速度がほぼ0で、Directionが0ではない時、足踏みさせる
            if (    (Mathf.Abs(v) <= float.Epsilon)
                &&  (Mathf.Abs(h) > float.Epsilon))
            {
                anim.SetFloat("Speed", rotateWalkSpeed);
            } 
            else
            {
                anim.SetFloat("Speed", v);                          // Animator側で設定している"Speed"パラメタにvを渡す
            }
            anim.speed = animSpeed;                             // Animatorのモーション再生速度に animSpeedを設定する
```

出来たら、上書き保存をして、Unityで再生してください。左右キーでその場回転すると、歩きアニメが再生されるようになります。

