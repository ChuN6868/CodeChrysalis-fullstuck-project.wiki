# AngularでのCSVインポート実装

## 最低限の読み取り（～console.logでの出力）の実装
conponent.tsで下記の関数を作成
```code
  /** ファイルのオブジェクト自体の読み取り */
  onFileSelected(event: Event): void {
    const target = event.target as HTMLInputElement;
    const file = target.files?.[0];
    if (file && file.type === 'text/csv') {
      this.readCsv(file);
      console.log('aa');
    }
  }

  /** 読み込んだCSVファイルオブジェクトの中身の読み取り */
  private readCsv(file: File): void {
    const reader = new FileReader();
    reader.onload = (e) => {
      const csvContent = e.target?.result as string;
      console.log('CSVファイルの内容: ', csvContent);
      // 解析処理

      /** 行ごとに分割して表示 */
      const lines = csvContent.split('\n').filter((line) => line.trim() !== '');
      console.log('CSVデータ（行ごと）: ', lines);

      /** カンマ区切りで分割し、2次元配列として表示 */
      const csvData = lines.map((line) =>
        line.split(',').map((cell) => cell.trim())
      );
      console.log('CSVデータ（解析後）: ', csvData);
    };
    reader.readAsText(file, 'UTF-8');
  }
```

htmlで下記のコードを記述
```code
<input type="file" accept=".csv" (change)="onFileSelected($event)" />
```

## 品質を向上させる場合
下記観点で品質向上が可能
1. エラーハンドリングの強化
2. ファイルバリデーションの強化
3. 型安全性の向上
4. CSVパース処理の改善
5. コードの可読性向上

conponent.tsを下記のように修正
```code

```