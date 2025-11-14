# Google Speech-to-Text 文字起こしアプリ

Google Cloud Speech-to-Text APIを使用した音声文字起こしアプリケーションです。Google Colaboratoryで実行可能です。

## 機能

- 優先認識言語を2つ指定可能
- APIからのJSONレスポンスをそのまま表示
- 複数の音声フォーマットに対応（WAV, FLAC, MP3, OGG）
- 自動句読点挿入
- 信頼度スコア表示

## セットアップ

### 1. Google Cloud Platformの準備

1. [Google Cloud Console](https://console.cloud.google.com/)にアクセス
2. 新しいプロジェクトを作成または既存のプロジェクトを選択
3. Speech-to-Text APIを有効化
   - ナビゲーションメニュー > APIとサービス > ライブラリ
   - 「Cloud Speech-to-Text API」を検索して有効化
4. サービスアカウントキーの作成
   - ナビゲーションメニュー > APIとサービス > 認証情報
   - 「認証情報を作成」> 「サービスアカウント」
   - サービスアカウントを作成し、「キー」タブからJSONキーをダウンロード

### 2. Google Colabで実行

1. `google_speech_to_text_app.ipynb` をGoogle Colabで開く
   - [Google Colab](https://colab.research.google.com/)にアクセス
   - ファイル > ノートブックをアップロード > `google_speech_to_text_app.ipynb`を選択

2. セルを順番に実行
   - 各セルの再生ボタンをクリックまたは `Shift + Enter`

## 使用方法

### ステップ1: ライブラリのインストール
```python
!pip install google-cloud-speech
```

### ステップ2: 認証情報のアップロード
- サービスアカウントキー（JSON）をアップロード
- 自動的に環境変数に設定されます

### ステップ3: 音声ファイルのアップロード
- 文字起こししたい音声ファイルをアップロード
- 対応フォーマット: WAV, FLAC, MP3, OGG

### ステップ4: 優先言語の設定
```python
primary_language = "ja-JP"      # 第一優先言語（日本語）
secondary_language = "en-US"    # 第二優先言語（英語）
```

主な言語コード:
- 日本語: `ja-JP`
- 英語（米国）: `en-US`
- 英語（英国）: `en-GB`
- 中国語（簡体字）: `zh-CN`
- 韓国語: `ko-KR`

[全言語コードリスト](https://cloud.google.com/speech-to-text/docs/languages)

### ステップ5: 音声認識の実行とJSON表示
- セルを実行すると音声認識が開始されます
- APIからのJSONレスポンスが表示されます

## 出力例

### JSONレスポンス
```json
{
  "results": [
    {
      "alternatives": [
        {
          "transcript": "こんにちは、世界",
          "confidence": 0.98
        }
      ]
    }
  ]
}
```

## 注意事項

### 長時間音声
60秒以上の音声ファイルの場合は、`long_running_recognize`の使用を推奨します。

### サンプルレート
音声ファイルのサンプルレートが16000Hz以外の場合は、`sample_rate_hertz`を適切な値に変更してください。

### 料金
Google Cloud Speech-to-Text APIは従量課金制です。
- 最初の60分/月は無料
- それ以降は使用量に応じて課金されます

[料金詳細](https://cloud.google.com/speech-to-text/pricing)

## 高度な機能

ノートブックの設定を変更することで、以下の機能も利用可能です:

- `enable_word_time_offsets`: 単語レベルのタイムスタンプ
- `enable_speaker_diarization`: 話者識別
- `max_alternatives`: 複数の認識候補取得
- `profanity_filter`: 不適切な言葉のフィルタリング

## トラブルシューティング

### 認証エラー
- サービスアカウントキーが正しくアップロードされているか確認
- APIが有効化されているか確認

### エンコーディングエラー
- 音声ファイルのフォーマットとエンコーディング設定が一致しているか確認
- サンプルレートが正しく設定されているか確認

### 言語認識の精度
- 音声の品質を確認（ノイズが少ない、クリアな音声）
- 適切な言語コードが設定されているか確認

## ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 参考資料

- [Google Cloud Speech-to-Text Documentation](https://cloud.google.com/speech-to-text/docs)
- [Python Client Library](https://cloud.google.com/python/docs/reference/speech/latest)
- [言語サポート](https://cloud.google.com/speech-to-text/docs/languages)
