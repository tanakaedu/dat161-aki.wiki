- Unityでプロジェクトを開く
  - あるいは、[File]>[New Scene]で、新しいシーンで作業してもよい
- 3Dでも2Dでもかまわない

# 画面サイズベースでの文字サイズの調整
- [Hierarchy]ビューの[Create]から、[UI]>[Text]を選ぶ
  - Canvas と Text と EventSystem がシーンに追加される
- 画面サイズを想定する
  - A601なら、1280x720
  - iPhoneSE  1136 x 640
  - iPhone7  1920 x 1080
- [Game]ビューの[Free Aspect]をクリックして、想定したピクセル数を選ぶ。想定したピクセル数がない場合は、(+)を押して、自分でピクセル数を入力して、それにする
- [Hierarchy]ビューから[Text]を選択
- [Inspector]ビューの左上の[Rect Transform]欄の中の四角をクリックして、middleとcenterのところをクリックすると、画面の中心が基準になる
- 同様に四角をクリックして、[Alt]キーを押しながら、中央の四角を選ぶと、Textが画面中心を基準に表示される

ここまでで、文字が画面に表示される。ただ、画面サイズを変更しても、文字のサイズが変わらないので、画面の大きさによって、文字の表示のされ方が換わっちゃう。

- [Hierarchy]ビューから[Canvas]を選択
  - [Canvas Scaler]欄の[UI Scale Mode]が[Constant Pixel Size]になっている。これは、ピクセルサイズを固定する設定
  - 上記の欄を[Scale With Screen Size]に変更する。これで、スクリーンサイズをもとに、UIのスケールが合わせて調整されるようになる
  - [Reference Resolution]欄が表示されるので、これを想定した画面サイズに合わせる。たとえば、1280x720
  - [Match]欄を、0にすると、画面幅が基準になる。1にすると、画面高さが基準になる。これは、様子をみながら調整してください。1にしておいた方が、いいかも

以上で基本設定が終わったので、[Text]を選択して、実際に表示されるレイアウトにする。

- Horizontal OverflowとVertical Overflowのどちらも、Overflowにしておくと、文字を大きくしても、消えなくなる
- Alignmentで、文字を中央ぞろえや、右揃えに変更できる

# キャラクターにくっつける文字
キャラクターのゲームオブジェクトの子供に、Canvasを入れる。

## キャラクターを作る
- [Hierarchy]の[Create]から[3D Object]>[Sphere]を選択して、球を作る
- [Sphere]を、見えやすい場所に移動
- 球がベタの灰色だったら、[Hierarchy]の[Create]から[Light]>[Directional Light]で、平行光を追加
- [Hierarchy]ビューの作成した[Sphere]を選択して、右クリック>[UI]>[Canvas]でCanvasを作成
- 作成した[Canvas]を右クリックして、[UI]>[Text]を選択して、テキストを表示

## 移動の調整
この状態で、Sphereを動かすと、まだ、動きがくっついてこない。これを調整する。

- [Hierarchy]ビューの[Sphere]の下の[Canvas]を選択
- [Inspector]ビューの[Canvas]コンポーネントの[Render Mode]を[World Space]
  - World Spaceとは、ワールドビュー(3D空間)の座標系を使う設定。(0,0,0)が、3D空間の原点になる
  - デフォルトは、Screen Space(Overlay)。これは、スクリーンスペース、つまり、Gameビューの左下の座標が(0,0)の座標系

## 大きさの調整
これで、Sphereの移動と、Canvasの移動が一致。あとは、スケールが大きすぎるので、これを調整。

- [Hierarchy]ビューの[Sphere]>[Canvas]>[Text]を選択
  - [Inspector]ビューの左上の四角をクリックして、[middle][center]が交差する中心の四角をクリックして、[Alt]キーを押しながら、同じ場所をクリック
  - [Inspector]ビューの[Paragraph]欄の[Alignment]を、左右、上下とも、中央をクリック
- [Hierarchy]ビューの[Sphere]の下の[Canvas]を選択
  - [Inspector]ビューの[Canvas Scaler]コンポーネントで行う
  - [Dynamic Pixels Per Unit]は、動的なUnityの1単位の大きさに対する、ピクセル数。これを調整する
  - [Reference Pixels Per Unit]、Unityの1単位の大きさに対する、ピクセル数
  - 現在は、Unityの1の大きさが100ピクセルが初期値
  - [Main Camera]のサイズをチェックして、5になっていたとすると、画面中心から画面の上か下の端までの距離が5ということ。画面の高さが10単位ということ
  - 3Dモードだと、Sizeがない。その場合は、以下の手順でチェック
    - MainCameraのYを0にする
    - 文字をくっつけたいキャラクターを、画面上端まで移動させて、そのときのYの値の2倍が、画面のUnitの高さ。なので、画面の想定高さのピクセル数(今回は720)を、その値で割る
  - 今回、画面サイズは1280x720を想定しているので、720ピクセルが、10単位になるように設定すれば、想定したサイズになる
  - [Dynamic Pixels Per Unit]を「72」にする
- あとは、Textのフォントサイズを調整する
  - [Hierarchy]ビューの[Sphere]>[Canvas]>[Text]を選択
  - [Inspector]ビューの[Font Size]で、文字の大きさを調整する。おそらく1
  - もっと小さくしたり、細かい大きさの調整をしたい場合は、[Scale]欄の方で調整する
  - キャラクターの中心から、位置をずらす場合は、[Pos X]や[Pos Y]で調整

以上で、キャラクターにくっついたテキストを表示できる。同様の方法で、他のUIも設定できるので、Imageなどを利用すれば、画像のインターフェースも設定できる。


# 組み込みフォント

