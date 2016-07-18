> ここは Siv3D の新しいリファレンスです。  
> 7 月末に旧リファレンスからの移行が完了する予定です。

## ゲームとメディアアートのための C++ ライブラリ
"Siv3D" は C++ で楽しく簡単にインタラクティブなアプリケーションを作れるライブラリです。2D / 3D グラフィックスやオーディオを自在にコントロールし、Kinect や Leap Motion, カメラやマイクといった様々なデバイスを使った複雑なインタラクションを短いコードで書けます。

## すぐに、なんでも、新しく  
アプリケーション開発を楽しむための最良のツールです。

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/siv3d/Feature-1.png?raw=true" width="231" height="238" align="left">
<br><h3>短いコード</h3>
数行～数十行のコードでインタラクティブなアプリケーションを開発できます。短時間で結果が得られるため、大学や専門学校のプログラミング教育でも活用されています。<br clear="left">

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/siv3d/Feature-2.png?raw=true" width="231" height="238" align="left">
<br><h3>音や画像を扱う豊富な機能</h3>
音楽の再生や画像の表示、テンポやピッチの変更、波形編集、画像加工、AR マーカーの検出、Twitter への画像投稿といった様々な処理を易しいコードで実現します。<br clear="left">

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/siv3d/Feature-3.png?raw=true" width="231" height="238" align="left">
<br><h3>10 種類以上の入力機器</h3>
Kinect, Leap Motion, マイク、Web カメラ、ペンタブ、ゲームコントローラ、マルチタッチ、Arduino など、10 種類以上の入力機器を、2, 3 行のコードの追加で活用できます。<br clear="left">

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/siv3d/Feature-4.png?raw=true" width="231" height="238" align="left">
<br><h3>最新の C++ 規格</h3>
すべてのコードが最新の C++11/14 規格で書かれているため、Siv3D を使うことで新しい C++ の書き方を学習できます。(最新の C++ について知りたい方は こちら )<br clear="left">


## 完成への最短距離  
洗練されたコードで、あらゆるアイデアを明快に表現します。

<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">
```cpp
# include <Siv3D.hpp>

void Main()
{
    const Font font(30);

    while (System::Update())
    {
        Circle(Mouse::Pos(), 100).draw();

        font(Mouse::Pos()).draw(50, 200, Palette::Orange);
    }
}
```

<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">



<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">



<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">



<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">


<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">



<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">


<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">



<img src="" width="320" height="240" align="right">
図形と文字<br clear="right">

