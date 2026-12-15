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
│   ├── s3.yml             # S3・CloudFront
│   └── github-oidc.yml    # GitHub Actions 用の OIDC ロール
├── .github/workflows/
│   ├── deploy-backend.yml   # テスト → ECR→ECSへのデプロイ
│   ├── deploy-frontend.yml  # ビルド → S3へのデプロイ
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

# 7. GitHub Actions 用の OIDC ロール（ほかのスタックに依存しないので、いつ作ってもよい）
aws cloudformation deploy --template-file infra/github-oidc.yml --stack-name aws-memo-github-oidc --region ap-northeast-1 \
  --capabilities CAPABILITY_NAMED_IAM
```

GitHub Actions が AWS にログインするための OIDC プロバイダー（`token.actions.githubusercontent.com`）は、AWS アカウントに 1 つしか作れない。ほかのプロジェクトですでに作っていると 7 が失敗するので、そのときは `infra/github-oidc.yml` を既存のものを参照する形に変える（テンプレートの冒頭のコメントを参照）。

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

### 5. GitHub Actions の変数と Secret の設定

GitHub Actions は OIDC で IAM ロールを引き受けて AWS にデプロイするので、アクセスキーは使わない。リポジトリの **Settings → Secrets and variables → Actions** に、ロールの ARN（Variables）とアカウント ID（Secrets）を登録する。ECR・ECS・S3・CloudFront・Cognito の値は、ワークフローが決まった名前とスタックの出力から取り出すので、登録しない。

| 名前 | 種類 | 説明 |
|---|---|---|
| `AWS_DEPLOY_ROLE_ARN` | Variable | `infra/github-oidc.yml` のスタックの出力 `DeployRoleArn`（`arn:aws:iam::<account-id>:role/aws-memo-github-actions`）。未登録だとデプロイはスキップされる |
| `AWS_ACCOUNT_ID` | Secret | AWS のアカウント ID。ワークフローでは値を使わず、ログで伏せるためだけに参照する |

リポジトリは公開していて、Actions のログは誰でも読める。アカウント ID はロールの ARN・ECR の URL・S3 のバケット名に含まれ、変数の値はログで伏せられない。Secret に登録した値は、ログのどこに出ても（文字列の一部でも）`***` に置き換わる。`AWS_DEPLOY_ROLE_ARN` だけを登録して `AWS_ACCOUNT_ID` を登録しないと、デプロイは最初に止まる。

```bash
gh variable set AWS_DEPLOY_ROLE_ARN --body "$(aws cloudformation describe-stacks --stack-name aws-memo-github-oidc \
  --region ap-northeast-1 --query "Stacks[0].Outputs[?OutputKey=='DeployRoleArn'].OutputValue" --output text)"
aws sts get-caller-identity --query Account --output text | gh secret set AWS_ACCOUNT_ID
```

ロールを引き受けられるのは、このリポジトリの `main` ブランチで動くワークフローだけ。

### 動作確認

```bash
curl http://<alb-dns>/health
# → {"status":"ok"}
```

## CI/CD フロー

作業ブランチ（`feature/*`・`fix/*`）から `develop` へ PR を出し、`develop` から `main` への PR でリリースする。`main` と `develop` へは PR 経由でしか入れられず、`branch-policy`（PR の向きとブランチ名の検査）が通らない PR はマージできない（GitHub のルールセット）。テストとビルドは必須にしておらず、成功を確かめてからマージする。

| きっかけ | 実行される内容 |
|---|---|
| `develop` 向けの PR、`hotfix/*` → `main` の PR | `backend/` 配下の変更時はバックエンドの pytest、`frontend/` 配下の変更時はフロントエンドのビルド |
| リリース PR（`develop` → `main`） | テストとビルドは実行しない（`develop` への PR で確認済み） |
| すべての PR | PR の向きとブランチ名の検査 |
| `main` への push（`backend/` 配下の変更） | pytest → ECR にイメージ push → ECS タスク更新 |
| `main` への push（`frontend/` 配下の変更） | ビルド → S3 にビルド成果物を sync → CloudFront キャッシュ削除 |

デプロイは手動実行もできる（`main` を選んだときだけ）。変数 `AWS_DEPLOY_ROLE_ARN` がないときは、デプロイをスキップする。AWS のスタックを削除するときは、この変数も削除する（変数を残したままだと、デプロイ先がなくて失敗する）。

> 現在は費用を止めるため AWS のリソースを削除しており、`main` への push でのデプロイはスキップされる。テストは AWS なしで実行できる。

## ライセンス

MIT License。詳細は [LICENSE](./LICENSE) を参照。
