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

### 初回デプロイの詳細手順

1. **Google Cloud SDK のインストール**:
```bash
# macOS の場合
brew install --cask google-cloud-sdk
```

2. **Google Cloud へのログイン**:
```bash
# ブラウザが開いてGoogleアカウントでログイン
gcloud auth login

# 設定の切り替え（複数の設定がある場合）
gcloud config configurations list
gcloud config configurations activate [CONFIG_NAME]
```

3. **プロジェクトの作成と設定**:
```bash
# プロジェクトの作成
gcloud projects create PROJECT_NAME --name="Hello FastAPI Demo"

# プロジェクトの設定
gcloud config set project PROJECT_NAME
```

4. **課金アカウントのリンク**:
```bash
# 課金アカウントの確認
gcloud billing accounts list

# 課金アカウントをプロジェクトにリンク
gcloud billing projects link PROJECT_NAME --billing-account=BILLING_ACCOUNT
```

5. **必要なAPIの有効化**:
```bash
gcloud services enable run.googleapis.com cloudbuild.googleapis.com containerregistry.googleapis.com
```

6. **IAM権限の設定**（Cloud Buildサービスアカウント用）:
```bash
# プロジェクト番号の取得
PROJECT_NUMBER=$(gcloud projects describe PROJECT_NAME --format="value(projectNumber)")

# 必要な権限の付与
gcloud projects add-iam-policy-binding PROJECT_NAME \
    --member="serviceAccount:$PROJECT_NUMBER@cloudbuild.gserviceaccount.com" \
    --role="roles/artifactregistry.writer"

gcloud projects add-iam-policy-binding PROJECT_NAME \
    --member="serviceAccount:$PROJECT_NUMBER@cloudbuild.gserviceaccount.com" \
    --role="roles/iam.serviceAccountUser"

gcloud projects add-iam-policy-binding PROJECT_NAME \
    --member="serviceAccount:$PROJECT_NUMBER@cloudbuild.gserviceaccount.com" \
    --role="roles/run.admin"
```

7. **Cloud Runへのデプロイ**:
```bash
gcloud run deploy $SERVICE_NAME \
  --source . \
  --platform managed \
  --region $REGION \
  --allow-unauthenticated \
  --port 8000
```

### デプロイ手順（2回目以降）

既にプロジェクトが設定済みの場合：

```bash
# プロジェクトの設定
gcloud config set project PROJECT_NAME

# Cloud Runへのデプロイ
gcloud run deploy $SERVICE_NAME \
  --source . \
  --platform managed \
  --region $REGION \
  --allow-unauthenticated \
  --port 8000
```

または、Cloud Build を使用したデプロイ:
```bash
gcloud builds submit --config cloudbuild.yaml
```

## API エンドポイント

- `GET /` - Hello メッセージを返す
- `GET /health` - ヘルスチェック
- `GET /items/{item_id}` - アイテムの取得
- `POST /items/` - アイテムの作成

## トラブルシューティング

- Cloud Run のログを確認:
```bash
gcloud run services logs read $SERVICE_NAME --region $REGION
```

- サービスの詳細を確認:
```bash
gcloud run services describe $SERVICE_NAME --region $REGION
```
