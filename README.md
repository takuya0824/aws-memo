# AWS Memo

Markdown で書けるシンプルなメモアプリ。

## 主な機能

- メールアドレスでのユーザー登録（確認コードによる認証）・ログイン
- Markdown エディタでメモを作成・編集・削除
- メモを「下書き」「投稿済み」で管理し、一覧で絞り込み
- 自分のメモだけが見える（ユーザーごとにデータを分離）

## スクリーンショット

メモ一覧（下書き・投稿済みで絞り込み）

![メモ一覧](./docs/images/screenshot-list.png)

メモの編集（左で Markdown を書き、右でプレビュー）

![メモの編集](./docs/images/screenshot-editor.png)

## 技術スタック

| レイヤー | 技術 | バージョン |
|---|---|---|
| フロントエンド | React + TypeScript + Vite | React 18 / TypeScript 5 / Vite 5 |
| バックエンド | Python / FastAPI | Python 3.12 / FastAPI 0.109 / SQLAlchemy 2.0 |
| データベース | RDS PostgreSQL | 15（ローカルは 16） |
| 認証 | Amazon Cognito | amazon-cognito-identity-js 6 |
| ホスティング | S3 + CloudFront | - |
| コンテナ | ECS Fargate + ECR | - |
| IaC | CloudFormation | - |
| CI/CD | GitHub Actions | - |

## アーキテクチャ構成図

![アーキテクチャ構成図](./docs/images/architecture.png)

## ディレクトリ構成

```
aws-memo/
├── frontend/              # React + TypeScript
├── backend/               # FastAPI
│   └── tests/             # pytest テスト
├── infra/                 # CloudFormation テンプレート
│   ├── vpc.yml            # VPC・サブネット・IGW
│   ├── cognito.yml        # Cognito User Pool
│   ├── rds.yml            # RDS PostgreSQL
│   ├── ecr.yml            # ECR リポジトリ
│   ├── ecs.yml            # ECS Fargate・ALB
│   └── s3.yml             # S3・CloudFront
├── .github/workflows/
│   ├── frontend.yml       # S3へのデプロイ
│   ├── backend.yml        # ECR→ECSへのデプロイ
│   └── branch-policy.yml  # PR の向きとブランチ名の検査
├── docker-compose.yml     # ローカル開発環境
├── .env.example           # 環境変数サンプル
└── docs/images/           # README の画像（構成図・スクリーンショット）
```

## 必要な環境

| ツール | バージョン |
|---|---|
| Docker / Docker Compose | Compose v2（`docker compose` コマンド） |
| Node.js | 20（フロントエンドを Docker 外でビルドする場合） |
| Python | 3.12（テストを Docker 外で実行する場合） |
| AWS CLI | v2（AWS へデプロイする場合） |

## セットアップ手順

### 1. ローカル開発

```bash
cp .env.example .env  # 環境変数を設定
docker compose up --build
```

| サービス | URL |
|---|---|
| フロントエンド | http://localhost:5173 |
| バックエンド API | http://localhost:8000 |
| DB | localhost:5433 (postgres/postgres) |

#### 環境変数

`.env` に設定する。

| 変数名 | 説明 | 例 |
|---|---|---|
| `DATABASE_URL` | バックエンドが接続する DB の URL | `postgresql://postgres:postgres@db:5432/awsmemo` |
| `COGNITO_USER_POOL_ID` | Cognito User Pool ID（フロントエンド・バックエンドの両方で使用） | `ap-northeast-1_XXXXXXXXX` |
| `COGNITO_CLIENT_ID` | Cognito アプリクライアント ID（フロントエンド・バックエンドの両方で使用） | `XXXXXXXXXXXXXXXXXXXXXXXXXX` |
| `COGNITO_REGION` | Cognito のリージョン | `ap-northeast-1` |

#### テスト

```bash
cd backend
pip install -r requirements-dev.txt  # テスト用の依存（pytest）も入る
pytest tests/ -v
```

SQLite を使い、認証もテスト用に差し替えているため、DB や Cognito の準備は不要。

### 2. AWSインフラのデプロイ（CloudFormation）

依存関係の順にデプロイする。

```bash
# 1. VPC
aws cloudformation deploy --template-file infra/vpc.yml --stack-name aws-memo-vpc --region ap-northeast-1

# 2. Cognito
aws cloudformation deploy --template-file infra/cognito.yml --stack-name aws-memo-cognito --region ap-northeast-1

# 3. RDS
aws cloudformation deploy --template-file infra/rds.yml --stack-name aws-memo-rds --region ap-northeast-1 \
  --parameter-overrides DBPassword=<your-password>

# 4. ECR
aws cloudformation deploy --template-file infra/ecr.yml --stack-name aws-memo-ecr --region ap-northeast-1

# ※ ECS デプロイ前にバックエンドイメージを ECR へプッシュする（手順 3 参照）

# 5. ECS（ALB含む）
aws cloudformation deploy --template-file infra/ecs.yml --stack-name aws-memo-ecs --region ap-northeast-1 \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    ECRImageUri=<account-id>.dkr.ecr.ap-northeast-1.amazonaws.com/aws-memo-backend:latest \
    DBPassword=<your-password>

# 6. S3 + CloudFront
aws cloudformation deploy --template-file infra/s3.yml --stack-name aws-memo-s3 --region ap-northeast-1
```

### 3. バックエンドのビルド & デプロイ

```bash
# ECR ログイン
aws ecr get-login-password --region ap-northeast-1 \
  | docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-northeast-1.amazonaws.com

# ビルド & プッシュ（linux/amd64 指定が必要）
docker buildx build --platform linux/amd64 --provenance=false \
  -t <account-id>.dkr.ecr.ap-northeast-1.amazonaws.com/aws-memo-backend:latest --push ./backend

# ECS を最新イメージで再デプロイ
aws ecs update-service --cluster aws-memo-cluster --service aws-memo-service \
  --force-new-deployment --region ap-northeast-1
```

### 4. フロントエンドのビルド & デプロイ

```bash
# ビルド
VITE_COGNITO_USER_POOL_ID=<user-pool-id> \
VITE_COGNITO_CLIENT_ID=<client-id> \
npm run build --prefix frontend

# S3 へアップロード
aws s3 sync frontend/dist s3://<s3-bucket> --delete --region ap-northeast-1

# CloudFront キャッシュ削除
aws cloudfront create-invalidation --distribution-id <distribution-id> --paths "/*"
```

### 5. GitHub Secrets の設定

リポジトリの **Settings → Secrets and variables → Actions** に登録する。

| Secret名 | 説明 |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS アクセスキー |
| `AWS_SECRET_ACCESS_KEY` | AWS シークレットキー |
| `COGNITO_USER_POOL_ID` | Cognito User Pool ID |
| `COGNITO_CLIENT_ID` | Cognito Client ID |
| `ECR_URI` | ECR リポジトリ URI |
| `ECS_CLUSTER` | ECS クラスター名 |
| `ECS_SERVICE` | ECS サービス名 |
| `S3_BUCKET` | フロントエンド用 S3 バケット名 |
| `CF_DISTRIBUTION_ID` | CloudFront ディストリビューション ID |

### 動作確認

```bash
curl http://<alb-dns>/health
# → {"status":"ok"}
```

## CI/CD フロー

作業ブランチ（`feature/*`・`fix/*`）から `develop` へ PR を出し、`develop` から `main` への PR でリリースする。`main` と `develop` へは PR 経由でしか入れられず、テストと `branch-policy` が通らない PR はマージできない（GitHub のルールセット）。

| きっかけ | 実行される内容 |
|---|---|
| `main`・`develop` 向けの PR | バックエンドの pytest、フロントエンドのビルド（`frontend/` 配下の変更時）、PR の向きとブランチ名の検査 |
| `main` への push（`backend/` 配下の変更） | pytest → ECR にイメージ push → ECS タスク更新 |
| `main` への push（`frontend/` 配下の変更） | ビルド → S3 にビルド成果物を sync → CloudFront キャッシュ削除 |

デプロイは手動実行もできる（`main` を選んだときだけ）。

> 現在は費用を止めるため AWS のリソースを削除しており、`main` への push でのデプロイは失敗する。テストは AWS なしで実行できる。

## ライセンス

MIT License。詳細は [LICENSE](./LICENSE) を参照。
