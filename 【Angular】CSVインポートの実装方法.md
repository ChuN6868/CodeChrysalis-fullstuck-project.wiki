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
  /** ファイルのオブジェクト自体の読み取り */
  onFileSelected(event: Event): void {
    const target = event.target as HTMLInputElement;
    const file = target.files?.[0];

    if (!file) {
      console.warn('ファイルが選択されていません');
      return;
    }

    // CSVファイルの厳密なチェック
    if (!this.isValidCsvFile(file)) {
      console.error(
        'CSVファイル以外は選択できません。選択されたファイル:',
        file.name
      );
      return;
    }

    this.readCsv(file);
  }

  /**  */
  private isValidCsvFile(file: File): boolean {
    const validTypes = ['text/csv', 'application/csv', 'text/plain'];
    const validExtensions = ['.csv'];
    const hasValidType = validTypes.includes(file.type);
    const hasValidExtension = validExtensions.some((ext) =>
      file.name.toLowerCase().endsWith(ext)
    );

    return hasValidType || hasValidExtension;
  }

  /** 読み込んだCSVファイルオブジェクトの中身の読み取り */
  private readCsv(file: File): void {
    const reader = new FileReader();

    // エラーハンドリング
    reader.onerror = () => {
      console.error('ファイル読み取りエラー:', reader.error);
    };

    reader.onload = (e) => {
      try {
        const csvContent = e.target?.result;

        if (typeof csvContent !== 'string') {
          console.error('ファイル内容が文字列として読み取れませんでした');
          return;
        }

        console.log('CSVファイルの内容: ', csvContent);

        // より堅牢なCSV解析
        const parseData = this.parseCsvContent(csvContent);
        console.log('CSVデータ（解析後）:', parseData);
      } catch (error) {
        console.error('CSV解析エラー:', error);
      }
    };
    reader.readAsText(file, 'UTF-8');
  }

  private parseCsvContent(csvContent: string): string[][] {
    // 行ごとに分割（空行は除去）
    const lines = csvContent
      .split(/\r?\n/) // Windows/Unix両方の改行に対応
      .filter((line) => line.trim() !== '')
      .filter((line) => !line.startsWith('#')); // コメント行を除去
    console.log('CSVデータ（行ごと）:', lines);

    // より堅牢なCSVパース（引用符対応）
    const csvData = lines.map((line) => this.parseCSVLine(line));

    return csvData;
  }

  private parseCSVLine(line: string): string[] {
    const result: string[] = [];
    let current = '';
    let inQuotes = false;

    for (const char of line) {
      if (char === '"') {
        inQuotes = !inQuotes;
      } else if (char === ',' && !inQuotes) {
        result.push(current.trim());
        current = '';
      } else {
        current += char;
      }
    }

    result.push(current.trim());
    return result;
  }
```