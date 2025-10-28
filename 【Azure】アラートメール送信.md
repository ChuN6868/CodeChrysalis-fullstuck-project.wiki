# アラートメール送信

## リソース
「ログ検索警告ルール」のリソースにて、アラートの"条件（KQL）"や"アクション（メールアドレス設定など）"を設定する

## KQL
下記のようなクエリを作成する（criticalとerrorの二つのうち、errorの場合）
```
union exceptions, traces
| where customDimensions.monitorFlag == true
| where severityLevel == 3
| where cloud_RoleName == "www-HOGEHOGE-backend-p(←WebAppsのリソース名)"
```
## 補足
作成したKQLは、「Application Insights」のリソースにて、監視 > ログ > 簡易モード⇒KQLモード で検証ができる