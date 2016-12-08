Siv3D のプロジェクトを git で管理する場合は、以下の .gitigonre を使うと便利です。

https://github.com/Siv3D/gitignore/blob/master/Siv3D.gitignore

- Visual Studio が生成する中間ファイルや出力ファイルを除外します
- サイズが大きい Siv3D の Engine フォルダを除外します
- Siv3D アプリが作成するログ (HTML ファイル) と Screenshot フォルダを除外します

プロジェクトをクローンした場合、必要な Engine フォルダは他の Siv3D プロジェクトからコピーしてください。