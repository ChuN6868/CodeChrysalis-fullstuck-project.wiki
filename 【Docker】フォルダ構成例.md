# 未検証
生成AIでDockerを用いてチーム開発する際のフォルダ構成例を調べたのでメモ
## 前提
下記のようなコマンドだけで誰でも起動でき、端末間の差によって起動できない・できるが発生しないようにする
```
$ git clone https://github.com/dataich/sample-docker.git
$ cd sample-docker
$ docker-compose up
```

## フォルダ構成
フロントはAngular、バックエンドはSpring bootにする場合
```
sample-docker/
├── backend/                  # Spring Boot アプリケーション
│   ├── Dockerfile
│   └── ...（src、pom.xml など）
│
├── frontend/                 # Angular アプリケーション
│   ├── Dockerfile
│   └── ...（src、angular.json など）
│
├── docker-compose.yml        # フロント・バック統合起動用
└── README.md                 # 起動手順などのドキュメント

```

## dockerファイルの中身
docker-compose.ymlの中身を下記のように記述
```
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    networks:
      - app-network
    depends_on:
      - frontend

  frontend:
    build: ./frontend
    ports:
      - "4200:4200"
    networks:
      - app-network

networks:
  app-network:
```

## プロジェクトの作成手順
### 🔹 Step 1：ルートディレクトリの作成
```
mkdir sample-docker
cd sample-docker
```

### 🔹 Step 2：Spring Boot アプリの作成
```
mkdir backend
cd backend
```

* Spring Initializr を使うと簡単（Web GUI または CLI）

* 必要な設定（Web GUIの場合）：
  * Project: Maven
  * Language: Java
  * Spring Boot: 最新安定版
  * Dependencies: Spring Web, Spring Boot DevTools, Lombok など必要に応じて

ダウンロード後、backend/ に展開して以下の構成にする：
```
backend/
├── src/
├── pom.xml
└── Dockerfile ← 後で作る
```

### 🔹 Step 3：Angular アプリの作成
```
cd ../
mkdir frontend
cd frontend
ng new my-app --directory . --skip-git
```
※ @angular/cli が必要です。未インストールなら：
```
npm install -g @angular/cli
```
* 途中で Routing → Yes or No（必要に応じて）
* CSS or SCSS → お好みで

```
frontend/
├── src/
├── angular.json
├── package.json
└── Dockerfile ← 後で作る
```

### 🔹 Step 4：Dockerfile の作成
#### 🔸 backend/Dockerfile
Dockerfile
```
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY --from=build /app/target/*.war app.war
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.war"]
```
↓使用しているバージョン的に
こちらかも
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

#### 🔸 frontend/Dockerfile（開発用）
Dockerfile
```
# Node.js v20.18.0 を使用
FROM node:20.18.0-alpine

# 作業ディレクトリを作成
WORKDIR /app

# package.jsonとpackage-lock.jsonを先にコピー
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
* ※ package.json の start に ng serve があることを確認。

また、package.jsonのstartのscriptを下記のように修正
```
 "scripts": {
    "ng": "ng",
    "start": "ng serve --host 0.0.0.0", // ←ここ！
    "build": "ng build",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  },
```

### 🔹 Step 5：docker-compose.yml をルートに作成
```
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    networks:
      - app-network

  frontend:
    build: ./frontend
    ports:
      - "4200:4200"
    networks:
      - app-network
    volumes:
      - ./frontend:/app
      - /app/node_modules

networks:
  app-network:
```

### 🔹 Step 6：動作確認
```
docker-compose up --build
```

* Angular： http://localhost:4200/
* Spring Boot： http://localhost:8080/

# 確認コマンド
## Docker
```
docker --version
```

## Docker compose
```
docker compose version
```

## Node.js
```
node -v
// 実行結果は、v20.18.0
```

## npm
```
npm -v
```

## Angular CLI
```
ng version
```

## Java
```
java -version
// 実行結果は、openjdk version "17.0.15" 2025-04-15 LTS
```

## Maven
```
mvn -v
// 実行結果は、Apache Maven 3.9.10 (5f519b97e944483d878815739f519b2eade0a91d)
```