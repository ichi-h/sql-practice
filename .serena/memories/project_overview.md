# Project Overview

- Purpose: MySQL 8.4 を使って SQL 学習を行うための最小プロジェクト。
- Runtime: Docker + Docker Compose で MySQL コンテナを起動する。
- Main files:
  - `docker-compose.yml`: MySQL サービス定義、ポート公開、永続ボリューム、practice ディレクトリのマウント。
  - `mysql/Dockerfile`: `mysql:8.4` ベースの学習用イメージ。
  - `mysql/practice/`: 学習用 SQL ファイル置き場。
  - `README.md`: セットアップ方法、接続情報、学習の進め方。
- Current structure is small and scaffold-oriented; SQL contents are placeholders for now.