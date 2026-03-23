# sql-practice

MySQL 8.4 を Docker + Docker Compose で立ち上げ、SQL 学習を進めるためのプロジェクトです。

## ディレクトリ構成

```text
.
├── docker-compose.yml
├── mysql
│   ├── Dockerfile
│   └── practice
│       ├── create_tables.sql
│       ├── insert_data.sql
│       └── etc.
└── README.md
```

## セットアップ

以下のコマンドで MySQL コンテナを起動します。

```bash
docker compose up -d --build
```

停止する場合は以下を実行します。

```bash
docker compose down
```

データボリュームも削除して初期化したい場合は以下を実行します。

```bash
docker compose down -v
```

## 接続情報

- Host: `127.0.0.1`
- Port: `3306`
- Database: `practice_db`
- User: `practice_user`
- Password: `practice_pass`
- Root Password: `root`

## 接続例

ホスト側に MySQL クライアントがある場合:

```bash
mysql -h 127.0.0.1 -P 3306 -u practice_user -ppractice_pass practice_db
```

コンテナ内から接続する場合:

```bash
docker compose exec mysql mysql -u root -proot
```

## 学習用SQL

学習用の SQL は `mysql/practice/` に配置しています。

- `create_tables.sql`: テーブル定義を書く
- `insert_data.sql`: サンプルデータ投入SQLを書く

必要に応じて `select_examples.sql` や `join_examples.sql` などを追加してください。

## 学習の進め方例

1. `create_tables.sql` にテーブル定義を書く
2. `insert_data.sql` に初期データを書く
3. MySQL に接続して SQL を手動実行する
4. 学習テーマごとに SQL ファイルを追加する
