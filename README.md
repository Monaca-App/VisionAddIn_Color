<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_Color - LED 点灯色・点滅判定アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Planned%20(Phase%201)-yellow.svg)]()

## 📖 概要

**VisionAddIn_Color** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **HSV 色空間による LED 点灯色・点滅判定専用アドオン（`VisionAnalysis.Color.dll`）** です。

基板検査・電源装置検査・制御盤検査などで目視確認に頼りがちなインジケータ LED の点灯色（赤・緑・青・黄・白・消灯）および点滅状態を、市販 USB カメラと標準 `.xlsx` ワークシートだけで自動合否判定します。軽量な自前 HSV 解析エンジンとリアルタイム HSV ヒストグラム調整 UI により、照明環境に合わせたしきい値チューニングも直感的に行えます。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは現在設計・開発中（Phase 1 / MVP 予定）の公開予定製品です。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作する選択購入型アドオン（対応ライセンスファイル：`VisionAddIn_Color.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作予定）として提供されます。詳細マニュアルは **[Color 取扱説明書](./Manual/Color/Color取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **照明変動に強い HSV 色空間判定 ＆ 画素占有率出力**
   * ROI 内を HSV 色空間へ変換し、`RED` / `GREEN` / `BLUE` / `YELLOW` / `WHITE` / `OFF`（またはカスタム HSV 範囲）の画素占有率（%）を算出して定量的に合否判定（例：`OK:GREEN(42.5%)`）します。
2. **連続フレームサンプリングによる常時点灯／点滅／消灯の自動識別**
   * 点滅監視時間（例：`500` ms）を指定するだけで、複数フレームの輝度・色変化から常時点灯と点滅（エラー点滅等）を確実に識別します。
3. **軽量・外部ネイティブ依存ゼロの自前エンジン**
   * OpenCV などの大型ネイティブライブラリを一切不要とする軽量実装で、起動・判定ともに高速動作します。

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 4） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_CheckColor`** | `P1`: ROI 名<br>`P2`: 期待色（`RED` / `GREEN` / `BLUE` / `YELLOW` / `WHITE` / `OFF` / `AUTO`）<br>`P3`: 最小占有率%（既定 `15`）<br>`P4`: 点滅監視 ms（任意） | `OK:GREEN(42.5%)` ／ `NG:OFF(0.2%)` | 電源・ステータス LED の点灯色・消灯・点滅自動合否判定 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **同梱エンジン** | 軽量自前 HSV 色空間解析エンジン（外部ネイティブライブラリ不要） |
| **対応ライセンス** | `VisionAddIn_Color.License`（未配置時は 10 分間試用モード予定） |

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

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
