# 手順
## 依存関係の設定
pom.xmlに下記のようにdependencyを追記（場所はどこでもよい）
```
<!-- Migration Tools -->
<dependency>
	<groupId>org.flywaydb</groupId>
	<artifactId>flyway-core</artifactId>
	<version>11.9.1</version>
</dependency>
```

## flywayの設定
application.propertiesに下記を追記
```
spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration
spring.flyway.baseline-on-migrate=true
```