# feature flg
Azureの機能で、mainブランチに継続的に変更を反映させ、機能を追加したとして、その機能をユーザーが使えるかどうかをこのフラグを有効にするだけで切り替えができる

## ボタンの非活性（例）
html側
```code
<button
  [disabled]="!HogeCsvExportEnabled"
>
  CSV出力
</button>
```

component.ts側
```code
/** FeatureFlag制御プロパティ */
HogeCsvExportEnabled = false;
```

Azure portal側
* App Configurationのリソースで管理
  * 操作 > 機能マネージャー にて設定する