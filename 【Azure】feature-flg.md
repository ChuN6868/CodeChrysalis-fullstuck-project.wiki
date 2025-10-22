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
/** FeatureFlagサービス */
private featureFlagService = inject(FeatureFlagService);

/** FeatureFlag制御プロパティ */
HogeCsvExportEnabled = false;

ngOnInit(): void {
  // FeatureFlagデータのロード完了を待ってから状態確認
  this.featureFlagService
    .waitForLoad()
    .then(() => {
      this.loadFeatureFlags();
    })
    .catch((error) => {
      console.error('FeatureFlag取得タイムアウト:', error);
      // タイムアウト時はデフォルトのfalseで実行
      this.loadFeatureFlags();
    });

  this.その他関数();
}

/**
 * FeatureFlagの状態を確認
 */
private loadFeatureFlags(): void {
  this.HogeCsvExportEnabled =
    this.featureFlagService.isEnabled(FEATURE_FLAGS.HOGE_CONTENTS_CSV_EXPORT);
}
```

constants.ts側
```code
/**
 * Feature Flag定数定義
 * Feature Flagの識別子を一元管理するための定数
 */
export const FEATURE_FLAGS = {
  /** HOGEコンテンツCSVエクスポート機能 */
  HOGE_CONTENTS_CSV_EXPORT: 'HogeCsvExport',
} as const;
```

Azure portal側
* App Configurationのリソースで管理
  * 操作 > 機能マネージャー にて設定する