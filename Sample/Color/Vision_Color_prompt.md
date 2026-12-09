# 拡張サンプルガイド：VisionAnalysis.Color

## 概要
LED 点灯色・HSV 占有率判定サンプル です。同梱の `TestImages/` を使用することで、実機カメラ不要で動作検証できます。

## 同梱ファイル
* `Vision_Color.csv`: `VisionAnalysis.Color` 向けシーケンス定義
* `Vision_Color.vemu.xml`: `VisionEmulator` 読込用 2 ステップ回帰パック（ポート `18101`）
* `TestImages/`: 良品（`01_ok.png`）・不良（`02_ng.png`）合成テスト画像

## 実行手順
1. `Vision.exe` の「フォルダを開く」から `TestImages` フォルダを選択して撮像・判定を確認します。
2. `VisionEmulator.exe` を使用する場合は `Vision_Color.vemu.xml` を読み込んで配信を開始します。

## 引数補足
* `Vis_CheckColor` の第 3 引数は最小占有率(%)（サンプル値 `"15"`）、第 4 引数は最小ピクセル数 `MinPx`（サンプル値 `"50"`）を指定します。