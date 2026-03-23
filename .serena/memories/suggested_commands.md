# Suggested Commands

- `docker compose config` : Compose 設定の妥当性確認
- `docker compose up -d --build` : MySQL 8.4 コンテナを起動
- `docker compose down` : コンテナ停止
- `docker compose down -v` : ボリュームも含めて初期化
- `docker compose exec mysql mysql -u root -proot` : コンテナ内 MySQL に接続
- `mysql -h 127.0.0.1 -P 3306 -u practice_user -ppractice_pass practice_db` : ホスト側クライアントから接続
- Linux utility commands commonly useful here: `ls`, `cd`, `find`, `grep`, `rg`, `git status`.