<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_Color - LED 点灯色・点滅判定アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

> [!TIP]
> **Excel と市販カメラだけで、目視の「LED 点灯色・消灯チェック」をワンクリック自動化！**  
> **VisionAddIn_Color** を使えば、基板・電源ユニット・制御盤のインジケータ LED が「赤・緑・青・黄・白・消灯」のどの状態かを自動判定し、 **合否結果（`OK:GREEN(42.5%)`）と判定枠つき証跡画像** を Excel 検査成績書へそのまま自動記録できます。  
> 外部ライブラリ不要・プログラミング不要で、ライセンス未配置でも **10 分間試用モード** と **テスト画像／VisionEmulator** ですぐに体験できます。

**VisionAddIn_Color** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **HSV 色空間による LED 点灯色・点滅判定専用アドオン（`VisionAnalysis.Color.dll`）** です。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_Color.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳しい手順・チューニング方法は **[Color 取扱説明書](./Manual/Color/Color取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## 🌟 導入メリット（Before / After）

| 比較項目 | 導入前（目視チェック・手入力） | 導入後（VisionAddIn_Color 導入） |
| :--- | :--- | :--- |
| **判定基準の安定性** | 照明や作業者によって「緑と黄」「暗点灯と消灯」の判断がぶれる | HSV 色空間の画素占有率（%）で毎回同一基準・客観数値で判定 |
| **複数 LED の同時確認** | 8 個・16 個の LED を 1 つずつ目視確認して見落としが起きる | ROI を複数登録すれば 1 回の撮像で全 LED を一瞬で一括判定 |
| **検査証跡の保全** | 「OK」と手入力するだけで点灯状態の証拠が残らない | `OK:GREEN(42.5%)` と判定枠つき画像を Excel 成績書へ自動貼付 |
| **導入・検証の手軽さ** | 専用画像処理装置の導入に高額コストと専門技術が必要 | 市販 USB カメラ＋Excel で即導入。カメラなしでも `FILE:<dir>` で検証可 |

---

## 🏭 こんな現場・業務におすすめ（活用シーン）

| 現場・業務 | 自動化できる検査内容 | 期待色指定の例 |
| :--- | :--- | :--- |
| **電子基板・電源装置の通電試験** | `POWER` の緑点灯と `ERROR` の消灯を同時判定 | `GREEN` / `OFF` |
| **制御盤・PLC 表示灯の出荷検査** | 運転（緑）・待機（黄）・異常（赤）・通信（青）の多色点灯チェック | `GREEN` / `YELLOW` / `RED` / `BLUE` |
| **通信機器・ルータの起動ステータス確認** | どの色が何 % 光っているかを自動検出（`AUTO`）＋点滅監視記録 | `AUTO` ＋ `P4` 点滅監視 ms |
| **家電・操作パネルのバックライト確認** | 白色 LED の点灯有無・光量不足（占有率低下）の検出 | `WHITE` |

---

## ✨ 主な機能・特徴

1. **照明変動に強い 6 色 HSV 色空間判定 ＆ 自動検出（`AUTO`）**
   * ROI 内の全画素を RGB → HSV へ変換し、`RED` / `GREEN` / `BLUE` / `YELLOW` / `WHITE` / `OFF` の 6 クラスへ分類。期待色の画素占有率（%）が最小占有率（既定 `15%`）以上かで定量的に合否判定（例：`OK:GREEN(42.5%)`）します。`AUTO` 指定時は最頻色を自動検出します。
2. **点滅監視記録 ＆ 複数 ROI 連続判定に対応**
   * 1 枚の撮像フレームから複数の LED ROI を連続判定でき、`P4`（点滅監視 ms）を指定すると監視時間情報付きで結果出力（例：`OK:GREEN(42.5%) [BlinkMonitor=500ms]`）します。
3. **軽量・外部ネイティブ依存ゼロの自前エンジン**
   * OpenCV などの大型ネイティブライブラリを一切不要とする純 C# 実装で、起動・判定ともに高速動作します。

---

## 🚀 最短 3 ステップ導入イメージ ＆ マクロ記述例

1. **カメラ（または `FILE:.\TestImages`）を開く**（実機カメラは AE / AWB を固定）
2. **LED 発光部に検査枠（ROI）を登録する**
3. **Excel シートから `Vis_CheckColor` を実行するだけ！**

```csv
,SEQUENCE, 010, Cam_Open, "FILE:.\TestImages"
,SEQUENCE, 020, Cam_SetROI, "ROI_LED1", "0.40,0.40,0.20,0.20"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_CheckColor, "ROI_LED1", "GREEN", "15", "500"
,SEQUENCE, 050, Cam_PasteToCell, "B10", "320,240"
,SEQUENCE, 060, Cam_Close
```

* **合格時のセル出力例**: `OK:GREEN(42.5%) [BlinkMonitor=500ms]`
* **不合格時のセル出力例**: `NG:OFF(98.2%)` ／ `NG:RED(38.0%)`

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 4） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_CheckColor`** | `P1`: ROI 名<br>`P2`: 期待色（`RED` / `GREEN` / `BLUE` / `YELLOW` / `WHITE` / `OFF` / `AUTO`、省略時 `AUTO`）<br>`P3`: 最小占有率%（0〜100、既定 `15`）<br>`P4`: 点滅監視 ms（任意） | `OK:GREEN(42.5%)` ／ `NG:OFF(0.2%)` | 電源・ステータス LED の点灯色・消灯・点滅自動合否判定 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **同梱エンジン** | 軽量自前 HSV 色空間解析エンジン（外部ネイティブライブラリ不要） |
| **対応ライセンス** | `VisionAddIn_Color.License`（未配置時は 10 分間試用モード対応） |

---

## 🔗 VisionAddIn 機能別アドオン・ラインナップ

| フェーズ | アドオン名 | 提供コマンド | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`VisionAddIn_Barcode`** | `Vis_ReadBarcode`（QR / 1D・2D 読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Barcode) |
| **Phase 1** | **`VisionAddIn_Color`** *(本ページ)* | `Vis_CheckColor`（LED 点灯色・点滅判定） | 本ページ |
| **Phase 1** | **`VisionAddIn_Inspect`** | `Vis_CheckPresence` / `Vis_DiffCheck`（部品有無・差分） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Inspect) |
| **Phase 2** | **`VisionAddIn_7Seg`** | `Vis_Read7Seg`（7 セグ数値読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_7Seg) |
| **Phase 2** | **`VisionAddIn_Ocr`** | `Vis_Ocr`（液晶・銘板 OCR） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Ocr) |
| **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim`（寸法・角度計測） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **Phase 3** | **`VisionAddIn_AI`** | `Vis_OnnxInfer`（ONNX 外観 AI 推論） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_AI) |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn_Color/raw/main/Setup/VisionAddIn_Color_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_Color_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Color/raw/main/Setup/VisionAddIn_Color_Setup.zip)）が直接ダウンロードされます。展開後、`VisionAnalysis.Color\setup.exe`（または `VisionAnalysis.Color.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn)** （`Vision.Setup` および `VisionAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/VisionAddIn_Color_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_Color/raw/main/Setup/VisionAddIn_Color_Setup.zip)（収録内容: `VisionAnalysis.Color/setup.exe`, `VisionAnalysis.Color/VisionAnalysis.Color.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Vision** をすべて終了します。
2. ダウンロードした **`VisionAddIn_Color_Setup.zip`** を展開し、 **`VisionAnalysis.Color/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.Color.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\VisionAddIn\Inspect\Color\` へ配置されます。
3. インストール完了後、Excel（または `Vision.exe`）を起動し、`Vis_CheckColor` コマンドが利用可能であることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionAnalysis.Color`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（VisionAddIn_Color）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥32,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_color) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥3,000** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_color) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥1,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_color) |

* ※ **ライセンスファイル名**: `VisionAddIn_Color.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\VisionAddIn_Color.License`（または `%USERPROFILE%\Desktop\Monaca\VisionAddIn_Color.License`、`VisionEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [VisionAddIn 本体 README](https://github.com/Monaca-App/VisionAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **詳細マニュアル**: [Color 取扱説明書](./Manual/Color/Color取扱説明書.Md)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
