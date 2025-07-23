# 環境構築
## 概要
ローカルにNode.jsもJavaもPostgreSQLも用意せず、Dockerのみで開発環境を用意できるようにする。

## 前提
ここではフロント・バックエンドのみのDockerはできる前提でPostgreSQLを追加する場合の話をする

## 手順
### 🔧 docker-compose.ymlの設定

#### ルートに.envおよび.gitignoreを作成
.envの作成
```
# PostgreSQL 設定
POSTGRES_DB=mydb
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres

# Spring Boot の DB接続設定
SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=postgres
```

.gitignoreの作成
```
.env
```

#### ルートにdocker-compose.ymlを作成
```
# version は削除推奨（Compose V2では不要）
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    networks:
      - app-network
    environment:
      - SPRING_DATASOURCE_URL=${SPRING_DATASOURCE_URL}
      - SPRING_DATASOURCE_USERNAME=${SPRING_DATASOURCE_USERNAME}
      - SPRING_DATASOURCE_PASSWORD=${SPRING_DATASOURCE_PASSWORD}
    depends_on:
      - db

  frontend:
    # フロントエンドのDockerfileがある場所を指定
    build: ./frontend
    # コンテナのimageとtagを指定（今回はtagを指定していないのでlatestとなる）
    image: devcontainer/frontend
    # コンテナ名の指定
    container_name: settlement-authority-frontend
    # 手動停止（docker stop）以外でコンテナが停止（クラッシュやエラーなど）した場合は自動的に再起動する
    restart: unless-stopped
    ports:
      - "4200:4200"
    networks:
      - app-network
    volumes:
      - ./frontend:/app
      - /app/node_modules

  db:
    image: postgres:15
    restart: always
    environment:
      # Dockerコンテナ上で生成するDB名をここで設定
      POSTGRES_DB: ${POSTGRES_DB}
      # DBのユーザー名およびパスワードの初期値をここで設定
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  pgdata:

networks:
  app-network:
```

* db サービスを追加：
  * コンテナ名は db（Spring Boot 側の JDBC URL に合わせています）
* backend の environment に Spring の接続情報を環境変数で渡します
* depends_on を使うことで、backend は db より後に起動します（ただし完全な起動待ちは行われません。healthcheck を追加すれば厳密に制御可能です）
* pgdata ボリュームを使ってDBデータを永続化

### 🧪 backendの作成
#### プロジェクトの作成
* SpringInitializrでプロジェクト作成（SpringWeb、PostgresDriver、MyBatisの依存関係を追加）

#### ファイルの作成
src/main/java/com/chun/backend/controller/HelloController.javaの作成
```
package com.chun.backend.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HellorController {
    @GetMapping("/api/hello")
    public String getHello() {
        return "Hellor World from Spring Boot";
    }
}
```

backend/src/main/resources/application.propertiesの修正
```
spring.application.name=backend

spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.hibernate.ddl-auto=update
```

#### Dockerfileの作成
バックエンドのルートに作成
```
# ---------- ビルド用ステージ ----------
FROM maven:3.9.10-eclipse-temurin-17 AS build

WORKDIR /app

# 依存関係のダウンロードをキャッシュするため先にpom.xmlをコピー
COPY pom.xml .
RUN mvn dependency:go-offline

# ソースコードをコピーしてビルド
COPY . .
RUN mvn clean package -DskipTests

# ---------- 実行用ステージ ----------
FROM eclipse-temurin:17-jdk

WORKDIR /app

# build ステージから jar ファイルをコピー
COPY --from=build /app/target/*.war app.war

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.war"]
```


### ✅ frontendの作成
#### プロジェクトの作成
下記コマンドで作成
```
ng new frontend --standalone
```

#### ファイル修正
package.jsonのstartコマンドを下記のように修正（localhostからDockerコンテナのフロントにアクセスできないため）
```
"start": "ng serve --host 0.0.0.0",
```

#### Dockerfile作成
フロントのルートにDockerfileを作成し、中身は下記のようにする
```
# Node.js v20.18.0 を使用
# Docker hubで使用できるものを確認できる( https://hub.docker.com/_/node/tags )
FROM node:20.18.0-alpine

# 作業ディレクトリを作成
WORKDIR /app

# package.jsonとpackage-lock.jsonを先にコピー
# その他、npm installに必要なものもここでコピー
# ここでコピーしたものに変更がなければキャッシュが効いて、処理が少なくなる
COPY package*.json ./

# 依存関係をインストール
RUN npm install

# アプリ全体をコピー
COPY . .

# ポート4200でサーバを公開（ng serve のデフォルト）
EXPOSE 4200

# 開発用のコマンド（本番なら build 後に serve などに変更）
CMD ["npm", "run", "start"]
```

### 🚀 開発者がやること（手順まとめ）
```
git clone <your-repo>
cd <your-repo>
docker compose up --build
docker compose down
```

動作確認：
* Angular Frontend: http://localhost:4200/
* Spring Boot API: http://localhost:8080/
* PostgreSQL DB: 接続先 localhost:5432、ユーザー: postgres、パス: postgres