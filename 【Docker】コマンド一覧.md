# 🐳 Docker コマンド チートシート

## 🚀 コンテナ操作

| 操作内容               | コマンド                                | 補足説明 |
|------------------------|------------------------------------------|----------|
| コンテナ一覧表示       | `docker ps`                              | 実行中のみ |
| 停止中含む全て表示     | `docker ps -a`                           | 全てのコンテナ |
| コンテナ停止           | `docker stop <コンテナ名>`              | 強制終了は `kill` |
| コンテナ削除           | `docker rm <コンテナ名>`                | 停止済みのもののみ |
| コンテナ内へ入る       | `docker exec -it <コンテナ名> bash`     | シェル操作可能 |
| コンテナのログ確認     | `docker logs <コンテナ名>`              | アプリログの確認 |
| コンテナ再起動         | `docker restart <コンテナ名>`           | |

---

## 📦 イメージ操作

| 操作内容               | コマンド                               | 補足説明 |
|------------------------|------------------------------------------|----------|
| イメージ一覧表示       | `docker images`                         | ローカルにあるイメージ一覧 |
| イメージ削除           | `docker rmi <イメージ名 or ID>`         | 使用中は削除不可 |
| イメージビルド         | `docker build -t myapp .`               | タグ名付きでビルド |
| イメージ取得（pull）   | `docker pull postgres:15`               | Docker Hub から取得 |

---

## ⚙️ Docker Compose 操作

| 操作内容                    | コマンド                                  | 補足説明 |
|-----------------------------|-------------------------------------------|----------|
| ビルド＋起動（前面）        | `docker compose up --build`              | 初回や更新後 |
| バックグラウンド起動        | `docker compose up -d`                   | 非対話型起動 |
| ビルド＋非対話型起動        | `docker compose up --build -d`           | 最もよく使う |
| 停止＋削除                  | `docker compose down`                    | コンテナとネットワーク削除 |
| ボリュームも削除            | `docker compose down -v`                 | DB初期化などに |
| ログの確認                  | `docker compose logs -f`                 | リアルタイム |
| 特定サービスのログ          | `docker compose logs db`                 | PostgreSQLログなど |
| 特定サービス再起動          | `docker compose restart backend`         | |

---

## 🧱 ボリューム & ネットワーク操作

| 操作内容               | コマンド                                 | 補足説明 |
|------------------------|-------------------------------------------|----------|
| ボリューム一覧         | `docker volume ls`                       | |
| ボリューム削除         | `docker volume rm <ボリューム名>`        | 使用中は削除不可 |
| ネットワーク一覧       | `docker network ls`                      | |
| ネットワーク削除       | `docker network rm <ネットワーク名>`     | |

---

## 🔍 情報確認系コマンド

| コマンド                           | 説明 |
|------------------------------------|------|
| `docker inspect <対象>`           | コンテナ/イメージの詳細をJSON形式で表示 |
| `docker stats`                     | リアルタイムのリソース使用状況 |
| `docker system df`                | ディスク使用状況 |
| `docker system prune`             | 未使用のすべてのリソースを一括削除（注意） |

---

## 💡 よく使うワンライナー

```bash
docker compose up --build -d  # 再ビルドしてバックグラウンド起動
docker compose logs -f        # 全サービスのログをリアルタイム表示
docker compose exec db psql -U postgres  # PostgreSQLに接続
docker exec -it $(docker ps -qf "name=db") psql -U postgres
```

バージョン | コマンド形式 | 推奨度
-- | -- | --
Docker Compose V1 | docker-compose | ❌ 非推奨
Docker Compose V2 | docker compose | ✅ 推奨
