# 環境構築
## 概要
ローカルにNode.jsもJavaもPostgreSQLも用意せず、Dockerのみで開発環境を用意できるようにする。

## 前提

## 手順
### 🔧 PostgreSQL サービスの追加方法
docker-compose.yml の拡張例
```
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8080:8080"
    networks:
      - app-network
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mydb
      - SPRING_DATASOURCE_USERNAME=postgres
      - SPRING_DATASOURCE_PASSWORD=postgres
    depends_on:
      - db

  frontend:
    build: ./frontend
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
      POSTGRES_DB: mydb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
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

### ✅ 解説：
* db サービスを追加：
  * コンテナ名は db（Spring Boot 側の JDBC URL に合わせています）
* backend の environment に Spring の接続情報を環境変数で渡します
* depends_on を使うことで、backend は db より後に起動します（ただし完全な起動待ちは行われません。healthcheck を追加すれば厳密に制御可能です）
* pgdata ボリュームを使ってDBデータを永続化

### 🧪 Spring BootのDB接続確認用プロパティ例
backend/src/main/resources/application.properties:
```
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 🚀 開発者がやること（手順まとめ）
```
git clone <your-repo>
cd <your-repo>
docker-compose up -d
```

動作確認：
* Angular Frontend: http://localhost:4200/
* Spring Boot API: http://localhost:8080/
* PostgreSQL DB: 接続先 localhost:5432、ユーザー: postgres、パス: postgres