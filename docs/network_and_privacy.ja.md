# ネットワーク通信とプライバシー

本ドキュメントでは、YomiToku が行う可能性のあるネットワーク/インターネット通信について説明し、文書処理に関するプライバシーの懸念に対応します。

## 概要

**YomiToku は、利用状況や処理する文書に関する情報を外部サーバーに送信しません。** すべての文書処理（OCR、レイアウト解析、表認識）は、完全にローカルマシン上で行われます。

## YomiToku が行うネットワーク通信

### 1. Hugging Face Hub からのモデルダウンロード

YomiToku は、AI モデルの重みファイルをダウンロードするために、**初回実行時のみ** Hugging Face Hub に接続します。これがツールが行う唯一のネットワーク通信です。

**発生タイミング:** YomiToku またはそのモジュールを初めて実行したとき

**ダウンロードされるもの:**

| モデル | Hugging Face リポジトリ |
|-------|------------------------|
| 文字検出器 | `KotaroKinoshita/yomitoku-text-detector-dbnet-v2` |
| 文字認識器 | `KotaroKinoshita/yomitoku-text-recognizer-parseq-middle-v2` |
| レイアウト解析器 | `KotaroKinoshita/yomitoku-layout-parser-rtdtrv2-v2` |
| 表構造認識器 | `KotaroKinoshita/yomitoku-table-structure-recognizer-rtdtrv2` |

軽量モードでは、追加の軽量モデルがダウンロードされる場合があります：

| モデル | Hugging Face リポジトリ |
|-------|------------------------|
| 文字認識器（Tiny） | `KotaroKinoshita/yomitoku-text-recognizer-parseq-tiny` |

**送信されないもの:**

- 利用統計やテレメトリ
- 文書の内容やメタデータ
- ユーザー情報や識別子
- エラーレポートやクラッシュログ

### 2. その他のネットワーク通信なし

YomiToku は通常の動作中、**その他のネットワーク通信を行いません**：

- ❌ テレメトリや分析収集なし
- ❌ 文書内容の送信なし
- ❌ 利用追跡なし
- ❌ ホームへの通信機能なし
- ❌ 自動アップデートチェックなし

## オフライン利用

YomiToku は、初回のモデルダウンロード後は完全にオフラインで動作できます。事前にモデルをダウンロードしておくことで、最初からオフラインで利用することも可能です：

```bash
download_model
```

これにより、必要なすべてのモデルファイルがローカルディレクトリ（`KotaroKinoshita/`）にダウンロードされます。このフォルダを作業ディレクトリに配置すれば、YomiToku はインターネット接続なしでこれらのローカルモデルを使用します。

詳細は [インストール - オフライン環境での YomiToku の利用](installation.ja.md#オフライン環境での-yomitoku-の利用) を参照してください。

## データプライバシー保証

- **すべての OCR 処理はローカル:** 文書はマシン外に出ることはありません
- **クラウド処理なし:** 一部の OCR サービスとは異なり、YomiToku はすべてをローカルで処理します
- **データ収集なし:** 文書や利用状況に関する情報を収集、保存、送信しません
- **オープンソース:** ソースコードを確認することで、これらの主張を検証できます

## サードパーティライブラリに関する考慮事項

YomiToku はいくつかのサードパーティライブラリに依存しています。YomiToku 自体はモデルダウンロード以外のネットワーク通信を行いませんが、一部の依存関係には独自の動作がある場合があります：

- **Hugging Face Hub (`huggingface_hub`):** モデルダウンロードに使用。環境変数で無効にしない限り、Hugging Face に匿名の利用統計を送信する可能性があります。
- **PyTorch (`torch`):** 推論中にネットワーク通信を行いません。
- **ONNX Runtime (`onnxruntime`):** 推論中にネットワーク通信を行いません。

Hugging Face Hub のテレメトリを無効にするには、以下を設定できます：

```bash
export HF_HUB_DISABLE_TELEMETRY=1
```

## ソースコード検証

YomiToku のネットワーク関連コードは以下にあります：

- `src/yomitoku/cli/download_model.py` - 手動モデルダウンロードユーティリティ
- `src/yomitoku/base.py` - `from_pretrained()` によるモデル読み込み
- モデルファイル: `src/yomitoku/models/*.py` - Hugging Face 統合のための `PyTorchModelHubMixin` を使用

`src/yomitoku/` 内のすべての処理コードは、ネットワーク通信なしで完全にローカルで動作します。
