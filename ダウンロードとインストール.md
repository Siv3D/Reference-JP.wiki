<h2><img src="https://github.com/Siv3D/OpenSiv3D/blob/master/doc/siv3d_icon_48.png?raw=true" align="absmiddle"></a> Siv3D Package ダウンロード</h2>
| プラットフォーム | バージョン | 更新日 | 必要環境 |
|:---------------:|:---------------:|:-------------:|:------------------------------|
| Windows | <a href="http://siv3d.jp/downloads/Siv3D/Siv3DPackage(March2016).zip">:arrow_down: March 2016</a> | 2016.3.22 | Windows 7 SP1 / 8.1 / 10<br>Visual C++ 2015 Update 3 or newer |

## 1. Siv3D のインストール
- Siv3D Package をダウンロードし、適当なディレクトリに解凍します
 - Google Chrome ではダウンロードいただけません (※インストーラの相性の問題です)
 - インストール後は解凍したフォルダを移動させないでください

- Siv3D_Install.wsf を実行して、数秒待ちます　(<a href="https://github.com/Reputeless/Siv3D-Reference/blob/master/Version/March2016/Install/Troubleshooting.md" target="_blank">:warning: 実行できない場合</a>) 

<img src="https://github.com/Reputeless/Siv3D-Reference/blob/master/Version/March2016/Install/resource/install.png?raw=true">
- この画面が表示されたらインストールは完了です

## 2. プロジェクトの作成
- Visual Studio 2015 を起動し、メニューから | ファイル | → | 新規作成 | → | プロジェクト | を選択します

- | ▼テンプレート | → | ▼Visual C++ | の一覧にある | Siv3D(March2016) | を選択します

-  プロジェクト名を入力して | OK | を押します　(<a href="https://github.com/Reputeless/Siv3D-Reference/blob/master/Version/March2016/Install/Troubleshooting.md" target="_blank">:warning: 作成に失敗する場合</a>) 

- Main.cpp に以下のコードか用意されているので、ビルド・実行します　(<a href="https://github.com/Reputeless/Siv3D-Reference/blob/master/Version/March2016/Install/Troubleshooting.md" target="_blank">:warning: Main.cpp が見つからない、ビルドに失敗する場合</a>) 

```cpp
# include <Siv3D.hpp>

void Main()
{
	const Font font(30);

	while (System::Update())
	{
		font(L"ようこそ、Siv3D の世界へ！").draw();

		Circle(Mouse::Pos(), 50).draw({ 255, 0, 0, 127 });
	}
}
```
おめでとうございます！最初の Siv3D プログラムが動きました:satisfied:  