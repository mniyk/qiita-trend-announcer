# qiita-trend-announcer

Qiitaの過去24時間の投稿をいいね数の多い順に取得し、LLMでニュース原稿に要約、音声化してMP3を出力するツール。

## 構成

- 記事取得: Qiita API v2
- 原稿生成・評価: Ollama (LangGraphで生成→評価→再生成ループ)
- 音声合成: edge-tts

## セットアップ

```powershell
uv sync
```

### 必要な環境

- Python 3.14
- Ollama サーバー（モデル: `gpt-oss:20b`）
- Qiita アクセストークン

### 環境変数

```powershell
$env:QIITA_TOKEN = "your_qiita_access_token"
```

Qiitaアクセストークンは `https://qiita.com/settings/applications` で発行（スコープ: `read_qiita`）。

## 使い方

```powershell
uv run .\main.py
```

実行すると以下が行われます。

1. 過去24時間にQiitaに投稿された記事を全件取得
2. いいね順にソート
3. 上位から順に原稿生成・評価
4. 目標件数のOK原稿が貯まるまでループ
5. 番組原稿を組み立ててMP3に変換

出力: `news.mp3`

## 設定

`main.py` 冒頭の定数で調整可能。

| 定数 | 説明 | デフォルト |
|---|---|---|
| `OLLAMA_BASE_URL` | OllamaサーバーのURL | `http://192.168.0.50:11434` |
| `GEN_MODEL` | 原稿生成モデル | `gpt-oss:20b` |
| `EVAL_MODEL` | 評価モデル | `gpt-oss:20b` |
| `MAX_LOOPS` | 1記事あたりの最大リトライ回数 | `10` |
| `TARGET_OK_COUNT` | 採用する原稿の目標件数 | `3` |
| `TTS_VOICE` | 音声合成の声 | `ja-JP-NanamiNeural` |
| `OUTPUT_FILE` | 出力ファイル名 | `news.mp3` |
