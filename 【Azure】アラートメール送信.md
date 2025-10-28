# アラートメール送信

## リソース
「ログ検索警告ルール」にてアラートの"条件（KQL）"や"アクション（メールアドレス設定など）"を設定する

## KQL
下記のようなクエリを作成する
```
union exceptions, traces
| where customDimensions.monitorFlag == true
| where severityLevel == 3
| where cloud_RoleName == "www-HOGEHOGE-backend-p(←WebAppsのリソース名)"
```