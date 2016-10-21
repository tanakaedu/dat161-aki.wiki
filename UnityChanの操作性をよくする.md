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
- ジャンプはボタンを押す長さで高さを調節する
- Jump Powerを5などにしてジャンプさせると、着地前にアニメが終わって、空中で走り出してしまうのを直す
- 着地アニメでは移動を減速させる(可能なら砂埃を出す)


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
ジャンプしたときのカメラ位置が現在はユニティちゃんに寄りますが、どちらかというと引いてくれた方が自然です。ジャンプ時のカメラの位置は以下で確認できます。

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
- スクリプト名を「UnityChanControlScriptKai」にする
- 作成した[UnityChanControlScriptKai]をドラッグして、[Hierarchy]ビューの[unitychan_kai]にドロップ
- [UnityChanControlScriptKai]をダブルクリックして、エディターで開く
- [UnityChanControlScriptWithRgidBody]もエディターで開く
- [UnityChanControlScriptWithRgidBody]をすべてコピーして、[UnityChanControlScriptKai]の内容を削除してから貼り付ける
- [UnityChanControlScriptKai]ファイルのクラス名を[UnityChanControlScriptKai]にする
- [Unity]に切り替える
- [Hierarchy]ビューから[unitychan_kai]を選択
- [Inspector]ビューの[Unity Chan Control Script With Rigid Body(Script)]と[Unity Chan Control Script Kai(Script)]のパラメータを比較して、違う部分を[～Kai]の方に反映させる
- [Inspector]ビューの[Unity Chan Control Script With Rigid Body(Script)]の歯車アイコンをクリックして、[Remove Component]を選択してコンポーネントを削除

以上で、スクリプトを分けました。Unityを実行して、今まで通りに動作すればOKです。


## GUIなどの削除
メニュー画面を削除します。

- [UnityChanControlScriptKai]をエディターで開く
- OnGUI()関数を削除する
  - これで、解説などが表示されなくなります。
- [UnityChanControlScriptKai]と同様の手順で、[FaceUpdate]スクリプトから、[FaceUpdateKai]スクリプトを複製して、パラメータを移す
  - Unityに戻ってから、[Inspector]でパラメータを移すのを忘れずに
- [FaceUpdateKai]の[OnGUI]関数を削除する
- [UnityChanControlScriptKai]と同様の手順で、[RandomWind]スクリプトから、[RandomWindKai]スクリプトを複製して、パラメータを移す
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


# RigidbodyをCharacterControllerに変更する


# ジャンプ処理を分割する
## アニメのフレーム数を確認
Unityちゃんアセットには、4種類のジャンプモーションが用意されています。次の方法で確認できますのでモーションを見てみましょう。

- [Project]ビューから[UnityChan]>[Animations]フォルダーを開く
- [unitychan_JUMP00]を選択
- [Project]ビューから[UnityChan]>[Models]フォルダーを開く
- [unitycha]モデルをドラッグして、[Inspector]ビューの下のアニメーション欄にドロップ

以上で、モデルがアニメシーンで使われるようになるので、再生ボタンを押してみましょう。再生欄が小さい場合は、二重線のある灰色の場所をドラッグして、上に広げてください。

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

## パラメーターの追加
追加したいパラメーターは以下のものがあります。

- float Y速度(上昇から下降に切り替える際に利用)
- bool IsGrounded(下降からLocomotionに切り替えるのに利用)

以上を追加します。

- [Animator]ウィンドウの左上の[Parameters]をクリック
- [+]をクリックして、[Float]を選択して、「VelocityY」という名前にする
- [+]をクリックして、[Bool]を選択して、「IsGrounded]という名前にする

## 状態の追加
先に作成したジャンプアニメを状態として Animator に追加します。

- [Project]ビューから[UnityChan]>[Animations]フォルダーを開く
- [unitychan_JUMP00B]の左の三角をクリックして開く
- [JUMP FALL][JUMP FALL LOOP][JUMP ON GROUND][JUMP UP][JUMP UP LOOP]を選択して、ドラッグして、[Animator]ビューにドロップして、Animatorに追加する
- 以下のように配置する
![](https://github.com/tanakaedu/dat161-aki/blob/master/unitychanmove/img00.png)

## トランジションを作成する
アニメーションを切り替えるためのトランジション(Transition)を作成します。

- [Locomotion]を右クリックして、[Make Transition]を選択
- [JUMP UP]をクリックすると、線で結ばれて、トランジションが作成される
- 作成したトランジションをクリックして選択
- [Inspector]ビューから以下を設定
  - [Has Exit Time]のチェックをはずす
  - [Conditions]欄の[+]を押す
  - 選択肢をクリックして[Jump]を選択

以上で、Jumpパラメーターが設定されたら、[JUMP UP]にアニメが移行するようになります。JUMPへのトランジションが不要になったので、以下で削除してください。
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

# UnityChanの移動スクリプトを変更する
ここから大手術が始まります。Unityちゃんの動作をRigidbodyから、CharacterControllerに変更して、ジャンプ制御をまるまる入れ替えます。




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

