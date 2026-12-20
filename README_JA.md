<div align="center">

<h1 align="center">
  <img src="Android-App/MobiInfer-Android/app/src/main/res/mipmap-xxxhdpi/ic_launcher.webp" width="64" height="64" alt="MobiInfer App アイコン" />
  MobiInfer · Android（日本語版フォーク）
</h1>

**スマートフォン上で 30B〜35B クラスの LLM をローカル実行**

[![Release](https://img.shields.io/badge/release-v0.5.9--ja-blue)](https://github.com/yuga-hashimoto/Mobiinfer-Android/releases)
[![Upstream](https://img.shields.io/badge/upstream-IPADS--SAI%2FMobiinfer--Android-green)](https://github.com/IPADS-SAI/Mobiinfer-Android)
[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20arm64--v8a-3DDC84)](#)
[![License](https://img.shields.io/badge/license-Apache--2.0-lightgrey)](LICENSE)

日本語 | [中文](README.md) | [English](README_EN.md)

</div>

---

本リポジトリは [IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android)（v0.5.9）をベースにした**日本語版フォーク**です。アプリ全体の日本語ローカライズに加え、Meta Superintelligence Labs が公開した **Muse Glimmer 1.5 30B** をローカル実行できるようネイティブ推論エンジンおよびモデルマネージャーを拡張しています。

## 主な変更点（v0.5.9-ja）

- **完全日本語 UI 対応**
  - `values-ja/strings.xml` を追加し、チャット画面・モデルマネージャー・設定・ベンチマーク・OTA アップデータなど全画面を日本語化
  - `LocaleManager` に `日本語 (ja)` を追加し、システム言語が日本語の端末では初回起動時から日本語で表示
  - OTA 更新先を本フォークの GitHub Releases（`yuga-hashimoto/Mobiinfer-Android`）に設定
- **Muse Glimmer 1.5 30B 対応**
  - `llama.cpp` ベースのネイティブ推論エンジンに `muse-glimmer` アーキテクチャ（SWA / NoPE ハイブリッド Attention、QK-Norm、Attention Output Gate、SwiGLU FFN）および Muse Glimmer 1.0 / 1.5（Muse Spark Open 形式）チャットテンプレートを移植
  - モデルマネージャーのカタログに以下の 2 モデルを追加（アプリ内から直接ダウンロード可能）：
    - **Muse Glimmer 1.5 30B (UD-IQ2_XXS / 約 10.74 GB)** — Unsloth 量子化・省メモリ版（推奨 RAM: 16 GB 以上）
    - **Muse Glimmer 1.5 30B (INT4-Q4_K / 約 15.69 GB)** — Meta 公式 GGUF 版（推奨 RAM: 20〜24 GB 以上）

## ダウンロード & インストール

1. [GitHub Releases](https://github.com/yuga-hashimoto/Mobiinfer-Android/releases/latest) から `MobiInfer-Android-v0.5.9-ja.apk` をダウンロードして Android 端末（arm64-v8a / Android 7.0 以上）にインストールします。
2. アプリ起動後、モデルマネージャーから好みのモデル（Muse Glimmer 1.5 30B、Qwen4-35B-A3B、MiniCPM5-15B-A2.5B など）をダウンロードしてチャットを開始できます。

## 注意事項・制限

- **配布 APK のバックエンドについて**: 本リリースに添付している APK は macOS 環境でビルドしているため、**ARM CPU バックエンド（KleidiAI + OpenMP 有効）**構成です。Qualcomm Hexagon NPU / MOSS-Image 機能を有効にしたビルドが必要な場合は、Linux 環境で Qualcomm Hexagon SDK（`HEXAGON_SDK_ROOT`）を設定したうえでビルドしてください。
- **Muse Glimmer 1.5 のマルチモーダル（Vision `mmproj`）**: 現バージョンではテキスト推論（GGUF）のみ対応しています。画像入力用 `mmproj` は今後の対応予定です。

## ビルド方法

```bash
cd Android-App/MobiInfer-Android

# CPU バックエンドのみ（macOS / Linux で HEXAGON_SDK_ROOT なし）
./gradlew :app:assembleRelease

# Hexagon NPU を含むフルビルド（Linux + Qualcomm Hexagon SDK）
export HEXAGON_SDK_ROOT=/path/to/Hexagon_SDK
./gradlew :app:assembleRelease
```

## クレジット・ライセンス

- Upstream: [IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android)
- Muse Glimmer 1.5 architecture port based on [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
- License: [LICENSE](LICENSE)（元リポジトリのライセンス条件に準拠します）
