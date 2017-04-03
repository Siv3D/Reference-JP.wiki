## Siv3D April 2017
2017 年 4 月リリース予定  

- 新機能
  - **Myo 対応**
  - AC 電源の接続状況や、バッテリー残量の取得機能を追加 (Thanks @voidproc)
  - クライアント画面外での左クリックを検出する Input::LeftClicked(), Input::LeftPressed() を追加 
  - Camera2D::setTargetPos(), Camera2D::setTargetScale() を追加 (Thanks @hamukun8686)
  - ScalableWindow に ContentScale オプションを追加 (Thanks @hamukun8686)
  - Texture, TextureRegion に region() / regionAt() を追加 (Thanks @Rinifisu)
  - CheckBox, RadioButton のテキスト色を変更可能に (Thanks 診断人)
  - 共役 Quaternion を求める Quaternion::operator - を追加 (Thanks @hamukun8686)
- バグ修正
  - Graphics3D::ResetScene() でシャドウの設定がリセットされなかったバグを修正
  - WindoState::windowSizing が常に false になっていたバグを修正
  - MemoryWriter の assert の不具合を修正 (Thanks @agehama_)
  - Light::attenuation の typo を修正 (Thanks @voidproc)
- 仕様変更
  - Vec2, Vec3, Vec4::setLength() の改善
  - Font::regionCenter() と同機能の Font::regionAt() を追加

実装計画  
- Visual Studio 2017 対応
- TaskSystem 更新 (Thanks @Rinifisu)
- Box2D バグ修正

## Siv3D June 2017

* カスタムレンダリングパス (Thanks @oigami013)
* drawShadow() のシェーダサポート (Thanks @oigami013)
* Box2D Joint 全種類対応 (Thanks @hamukun8686, @agehama_)
* Box2D 衝突検知 (Thanks @hamukun8686, @agehama_)
* 音声認識
* 文字のグリフ取得（文字を MultiPolygon として取得）
* 暗号化対応ファイルアーカイブ

## OpenSiv3D 0.0.9
2017 年 4 月リリース予定  
https://github.com/Siv3D/OpenSiv3D

## TODO

- UDP 通信
- RICOH THETA 対応
- スクリプト対応
- グラフ描画機能
- アセット登録を JSON に記述する機能
- 3D 描画時のレンダーターゲット変更
- 高度な地形レンダリング
- Deferred Rendering 時のビューポートの設定 (Thanks 夢旅人)
- 矢印描画の改善 (Thanks @Pctg_x8)
- GUITextField, GUITextArea の改善
- XInput コントローラの振動パターン作成
- 3D サウンドの改善（ディレイの追加）
- SSAO
- リバーブエフェクト
- LPF/HPF
- InfinitePlane 型
- Emitter
- 3D の矢印描画
- Bullet と連携しやすくする機能
- 不定形ウィンドウ (Thanks @Pctg_x8)
- ウィンドウモードでのカーソルクリッピング (Thanks @hamukun8686)
- FBX モデルファイル対応
- 対応する 3D モデルファイルフォーマットを増やす
- 光源の種類にスポットライトを追加
- GUI の Widget 追加 VerticalSlider
- SVG 読み込み
- MIDI 書き出し
- 描画するウィンドウを指定する機能
- Ellipse のあたり判定
- MMD ファイルの対応
- PMX ファイルの読み込み
- Vec2::write()
- 改行時を含むテキスト描画時の戻り値を改善 (Thanks @Sigureya)
- フォント描画に色などを指定するタグを適用 (Thanks @Sigureya)
- 図形からある点までの最短距離の計算
- OpenCV と連携しやすくする機能
- Web 版



