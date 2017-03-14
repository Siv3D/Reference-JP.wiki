## HSV とは

HSV とは、**色相（Hue）**, **彩度（Saturation）**, **明度（Value）** の 3 つの要素で色を表す方法です。  

色相は赤っぽい、青っぽいといった「色あい」を表します。色相を環状に並べたものを色相環といい、赤は 0°, 黄色は 60°といったように、円上の角度で表現されます。  

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/HSV/hue.png?raw=true" width="480" height="407">  

彩度は「鮮やかさ」を表します。色相が同じでも彩度が高ければ鮮やかに見え、低ければグレーに近くなります。彩度が 0 の場合は無彩色（黒、グレー、白）になります。  
明度は「明るさ」を表します。明度が高ければ明るい色に、低ければ暗い色になります。  

## HSV 型

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/HSV/hsv.png?raw=true" width="640" height="480">  

HSV 型の `h` は色相を色相環上の角度で表し、`s` は 0.0～1.0 の範囲で彩度を, `v` は 0.0～1.0 の範囲で明度を表します。  
これまで `Color` を使っていた場面で `HSV` を使えます。

```cpp
# include <Siv3D.hpp>

void Main()
{
	GUI gui(GUIStyle::Default);
	gui.add(L"H", GUIText::Create(L"", 60));
	gui.addln(L"H", GUISlider::Create(0.0, 360.0, 0.0, 200));
	gui.add(L"S", GUIText::Create(L"", 60));
	gui.addln(L"S", GUISlider::Create(0.0, 1.0, 1.0, 200));
	gui.add(L"V", GUIText::Create(L"", 60));
	gui.addln(L"V", GUISlider::Create(0.0, 1.0, 1.0, 200));
	gui.add(L"Color", GUIText::Create(L""));

	while (System::Update())
	{
		const double h = gui.slider(L"H").value;
		const double s = gui.slider(L"S").value;
		const double v = gui.slider(L"V").value;
		const HSV hsv(h, s, v);

		gui.text(L"H").text = Format(L"H: {:.1f}"_fmt, h);
		gui.text(L"S").text = Format(L"S: {:.2f}"_fmt, s);
		gui.text(L"V").text = Format(L"V: {:.2f}"_fmt, v);
		gui.text(L"Color").text = Format(Color(hsv));

		Graphics::SetBackground(hsv);
	}
}
```

## HSV を使った描画のサンプル

<img src="https://github.com/Siv3D/Reference-JP/blob/master/resource/tutorial/HSV/hsv2.png?raw=true" width="640" height="480">  

```cpp
# include <Siv3D.hpp>

void Main()
{
	while (System::Update())
	{
		for (int32 y = 0; y < 12; ++y)
		{
			for (int32 x = 0; x < 16; ++x)
			{
				Rect(x * 40, y * 40, 40, 40).draw(HSV(x * 20, 1.0 - y / 12.0, 1.0));
			}
		}
	}
}
```

[← 前の章へ戻る](https://github.com/Siv3D/Reference-JP/wiki/経過時間の測定)　|　[- 目次 -](https://github.com/Siv3D/Reference-JP/wiki/入門チュートリアル)　|　[次の章へ進む →](https://github.com/Siv3D/Reference-JP/wiki/ファイルダウンロード)