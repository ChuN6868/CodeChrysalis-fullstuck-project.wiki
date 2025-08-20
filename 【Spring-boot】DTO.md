Spring bootのDTOの役割とコードとその解説をして。

<html>
<body>
<!--StartFragment--><h2 data-start="73" data-end="84">✅ DTOとは？</h2>
<p data-start="86" data-end="121"><strong data-start="86" data-end="115">DTO（Data Transfer Object）</strong> とは、</p>
<blockquote data-start="122" data-end="190">
<p data-start="124" data-end="190"><strong data-start="124" data-end="167">「データの受け渡し専用のクラス」<strong data-start="142" data-end="152">であり、主に</strong>コントローラーとサービス間</strong>や、<strong data-start="169" data-end="183">クライアントとの通信</strong>で使われます。</p>
</blockquote>
<hr data-start="192" data-end="195">
<h2 data-start="197" data-end="207">🎯 主な役割</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
用途 | 説明
-- | --
クライアントから受け取るデータ（リクエスト） | 例：UserRequestDto
クライアントに返すデータ（レスポンス） | 例：UserResponseDto
ドメインエンティティとは別管理 | ビジネスロジックに関係しない、表示用・通信用のクラス

</div></div>
<hr data-start="381" data-end="384">
<h2 data-start="386" data-end="402">✅ なぜ DTO が必要？</h2>
<h3 data-start="404" data-end="443">1. <strong data-start="411" data-end="443">エンティティ（DBモデル）と切り離して責務を分離するため</strong></h3>
<ul data-start="444" data-end="507">
<li data-start="444" data-end="476">
<p data-start="446" data-end="476">セキュリティ上の理由（DBのパスワードやIDを返したくない）</p>
</li>
<li data-start="477" data-end="507">
<p data-start="479" data-end="507">レスポンス用に整形された形式が必要（結合済み文字列など）</p>
</li>
</ul>
<h3 data-start="509" data-end="534">2. <strong data-start="516" data-end="534">変更の影響範囲を限定するため</strong></h3>
<ul data-start="535" data-end="570">
<li data-start="535" data-end="570">
<p data-start="537" data-end="570">エンティティ構造が変わっても、DTOを変えずにAPI互換性を保てる</p></li></ul><!--EndFragment-->
</body>
</html>


🧾 例：ユーザー登録のDTOとその使い方
① リクエスト用 DTO（クライアント → サーバ）
// UserRequestDto.java
package com.example.user.dto;

public class UserRequestDto {
    private String name;
    private String email;

    // Getter / Setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}


② レスポンス用 DTO（サーバ → クライアント）
// UserResponseDto.java
package com.example.user.dto;

public class UserResponseDto {
    private Long id;
    private String name;

    public UserResponseDto(Long id, String name) {
        this.id = id;
        this.name = name;
    }

    // Getter
    public Long getId() { return id; }
    public String getName() { return name; }
}

③ エンティティ（DBと直接対応）
// User.java
package com.example.user.entity;

import jakarta.persistence.*;

@Entity
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String email;

    // Getter / Setter（省略可）
}

④ Controller での使用例
// UserController.java
package com.example.user.controller;

import com.example.user.dto.UserRequestDto;
import com.example.user.dto.UserResponseDto;
import com.example.user.service.UserService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping
    public UserResponseDto createUser(@RequestBody UserRequestDto requestDto) {
        return userService.createUser(requestDto);
    }
}

⑤ サービス層での変換
// UserService.java
package com.example.user.service;

import com.example.user.dto.UserRequestDto;
import com.example.user.dto.UserResponseDto;
import com.example.user.entity.User;
import com.example.user.repository.UserRepository;

import org.springframework.stereotype.Service;

@Service
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    public UserResponseDto createUser(UserRequestDto dto) {
        User user = new User();
        user.setName(dto.getName());
        user.setEmail(dto.getEmail());

        User savedUser = userRepository.save(user);

        return new UserResponseDto(savedUser.getId(), savedUser.getName());
    }
}


<html>
<body>
<!--StartFragment--><h2 data-start="3216" data-end="3232">🧠 DTO設計のポイント</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
観点 | 内容
-- | --
クラス名 | 〇〇RequestDto, 〇〇ResponseDto, 〇〇Dto
フィールド名 | JSONと一致するようにキャメルケース
機能の単位 | Controller や API 単位に作るとスッキリします
変換 | ModelMapperやMapStructなどのライブラリで自動化も可能

</div></div>
<hr data-start="3663" data-end="3666">
<p data-start="3668" data-end="3730" data-is-last-node="" data-is-only-node="">もっと複雑なDTO（ネスト構造、リスト、Enum含むなど）も必要であれば教えてください。構成や設計方針もアドバイスできます！</p><!--EndFragment-->
</body>
</html>