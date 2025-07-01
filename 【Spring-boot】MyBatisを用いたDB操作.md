# フォルダ構成
```
src/
└─ main/
   ├─ java/
   │  └─ com/
   │     └─ example/
   │        └─ demo/
   │           ├─ controller/       ← REST APIのコントローラー層
   │           │   └─ UserController.java
   │           │
   │           ├─ service/          ← ビジネスロジック層
   │           │   └─ UserService.java
   │           │
   │           ├─ repository/       ← DBアクセス層（MyBatisのMapperインターフェース）
   │           │   └─ UserMapper.java
   │           │
   │           ├─ domain/           ← ドメインモデル（エンティティやDTO）
   │           │   └─ User.java
   │           │
   │           └─ DemoApplication.java  ← Spring Bootのメインクラス
   │
   └─ resources/
      ├─ application.properties      ← 設定ファイル
      ├─ mapper/                     ← MyBatisのSQLマッパーファイル（XML）
      │   └─ UserMapper.xml
      └─ db/
          └─ migration/              ← FlywayのマイグレーションSQLファイル

```

# 設定手順
## application.propertiesの編集
application.propertiesに下記を追加
```
mybatis.mapper-locations=classpath:mapper/*.xml
mybatis.type-aliases-package=com.example.demo.domain
```


## ドメインモデル作成(domain/User.java)
例）Userテーブルに対応するクラス（DBのカラムをオブジェクトとして紐づけるためのファイル）
```
package com.example.demo.domain;

public class User {
    private Long id;
    private String name;
    private String email;

    public User() {
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

## Mapper XMLを作成（src/main/resources/mapper/UserMapper.xml）
selectAllUsersというJavaで作成したメソッドとselect~というSQL文を対応させるためのファイル
```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<!-- namespaceはUserMapper.javaの完全修飾クラス名と一致させること -->
<mapper namespace="com.example.demo.repository.UserMapper">

  <select id="selectAllUsers" resultType="com.example.demo.domain.User">
    SELECT id, name, email FROM users
  </select>

</mapper>
```

## Mapperインターフェース作成
XMLファイルで設定したidと同じ名前のメソッドを定義し、紐づけるため
```
package com.example.demo.mapper;

import com.example.demo.domain.User;
import java.util.List;
import org.apache.ibatis.annotations.Mapper;

@Mapper
public interface UserMapper {
    List<User> selectAllUsers();
}
```

## サービスクラス作成（任意）
Mapperインターフェースをコントローラーから直接呼び出してもいいので任意となっている。  
ただし、ビジネスロジックが増えたり、処理が複雑になる場合は、サービス層を設けることで役割を分けやすく、保守性が高まる。  
※DB操作以外の処理（計算や検証など）をここでまとめるのが一般的。
```
package com.example.demo.service;

import com.example.demo.domain.User;
import com.example.demo.mapper.UserMapper;
import org.springframework.stereotype.Service;
import java.util.List;

@Service
public class UserService {
    private final UserMapper userMapper;

    public UserService(UserMapper userMapper) {
        this.userMapper = userMapper;
    }

    public List<User> getAllUsers() {
        return userMapper.selectAllUsers();
    }
}
```

## コントローラ作成（APIのエンドポイント）
```
package com.example.demo.controller;

import com.example.demo.domain.User;
import com.example.demo.service.UserService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.List;

@RestController
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/users")
    public List<User> getUsers() {
        return userService.getAllUsers();
    }
}
```
これでGET /users でDBからユーザ一覧を取得してJSONで返せます！

## 処理のイメージ
```
クライアント（ブラウザやPostman）
    ↓ HTTPリクエスト
UserController  ---呼び出し--->  UserService  ---呼び出し--->  UserMapper  ---実行--->  DB
    ↑                                        ↑                            ↑
    ↓ HTTPレスポンス                           DBからの結果を返す              SQLの結果

```