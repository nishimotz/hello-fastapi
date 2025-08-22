# Hello FastAPI - Google Cloud Run デプロイデモ

このプロジェクトは、FastAPIアプリケーションをGoogle Cloud Runにデプロイするデモです。

## プロジェクト構成

- `main.py` - FastAPIアプリケーション本体
- `requirements.txt` - Pythonの依存関係
- `Dockerfile` - コンテナイメージ定義（Python 3.13使用）
- `cloudbuild.yaml` - Cloud Build設定
- `.gcloudignore` - Cloud Buildで無視するファイル
- `.dockerignore` - Dockerビルドで無視するファイル

## ローカルでの実行

1. 依存関係のインストール:
```bash
pip install -r requirements.txt
```

2. アプリケーションの起動:
```bash
uvicorn main:app --reload
```

3. ブラウザで http://localhost:8000 にアクセス
   - API ドキュメント: http://localhost:8000/docs

## Google Cloud Run へのデプロイ

### 前提条件

- Google Cloud プロジェクトの作成
- gcloud CLI のインストールと認証
- Cloud Run API と Cloud Build API の有効化

### デプロイ手順

1. gcloud の設定:
```bash
gcloud config set project YOUR_PROJECT_ID
```

2. Cloud Build を使用したデプロイ:
```bash
gcloud builds submit --config cloudbuild.yaml
```

または、直接 Cloud Run にデプロイ:

```bash
# Dockerイメージのビルドとプッシュ
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/hello-fastapi

# Cloud Run へのデプロイ
gcloud run deploy hello-fastapi \
  --image gcr.io/YOUR_PROJECT_ID/hello-fastapi \
  --platform managed \
  --region asia-northeast1 \
  --allow-unauthenticated \
  --port 8000
```

## API エンドポイント

- `GET /` - Hello メッセージを返す
- `GET /health` - ヘルスチェック
- `GET /items/{item_id}` - アイテムの取得
- `POST /items/` - アイテムの作成

## 環境変数

必要に応じて以下の環境変数を設定できます：

- `PORT` - アプリケーションのポート（デフォルト: 8000）

## トラブルシューティング

- Cloud Run のログを確認:
```bash
gcloud run services logs read hello-fastapi --region asia-northeast1
```

- サービスの詳細を確認:
```bash
gcloud run services describe hello-fastapi --region asia-northeast1
```