# 機能まとめ
## プルダウンの作成方法
component.tsに最低限、下記の記載が必要
```
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { CommonModule } from '@angular/common';

@Component({
  imports: [
    FormsModule,
    CommonModule,
  ],
})
export class SampleComponent {
  years = ['2024', '2025', '2026'];
  selectedYear = '';
}
```

その後、component.htmlに下記のように記載
```
<select
  [(ngModel)]="selectedYear"
  id="years"
  class="pulldown-class"
>
  <option *ngFor="let year of years" [value]="year">{{ year }}</option>
</select>
```

お好みでcssに下記のように記載
```
.pulldown-class {
  width: 100px;
  height: 30px;
  border-radius: 8px;
}
```

## 縦横スクロールの作成方法
component.htmlに下記のように記載
```
<div class="scroll-area">
  <div style="width: 2200px; height: 800px; background: lightgray"></div>
</div>
```

cssに下記のように記載
```
.scroll-area {
  border: 1px solid #333;

  /* 縦の画面サイズ100%が100vh */
  height: calc(100vh - 220px);

  /* 中身がはみ出たときだけスクロールバー表示 */
  overflow: auto;

  /* overflow: scroll 常にスクロールバーを表示（中身に関係なく） */
  /* overflow-x 横スクロールのみ制御 */
  /* overflow-y 縦スクロールのみ制御 */
}
```

自動的に縦横のスクロールバーが出現し、スクロール可能となる。

## アコーディオンの作成方法
まだ作成途中。下記のリンク先が参考になるかも。<br>
https://lab.dxo.co.jp/notes/web-design/accordion-menu#:~:text=%E6%9C%AC%E8%A8%98%E4%BA%8B%E3%81%A7%E3%81%AF%E3%80%81%E3%82%B3%E3%83%94%E3%83%9AOK%E3%81%AA%E3%82%A2%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA%E3%83%B3%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC%E3%81%AE%E5%AE%9F%E8%A3%85%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%9210%E7%A8%AE%E9%A1%9E%E7%B4%B9%E4%BB%8B%E3%81%97%E3%81%BE%E3%81%99%E3%80%82,details%E3%82%BF%E3%82%B0%E3%83%BBsummary%E3%82%BF%E3%82%B0%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9FHTML%E3%81%A0%E3%81%91%E3%81%A7%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B%E3%82%B7%E3%83%B3%E3%83%97%E3%83%AB%E3%81%AA%E3%82%A2%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA%E3%83%B3%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC%E3%81%8B%E3%82%89%E3%80%81CSS%E3%83%BBjQuery%E3%81%AA%E3%81%A9%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E8%A6%8B%E3%81%9F%E7%9B%AE%E3%82%84%E5%8B%95%E3%81%8D%E3%81%AB%E3%81%93%E3%81%A0%E3%82%8F%E3%81%A3%E3%81%9F%E3%82%A2%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%82%AA%E3%83%B3%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC%E3%81%BE%E3%81%A7%E3%80%81%E3%81%95%E3%81%BE%E3%81%96%E3%81%BE%E3%81%AA%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%92%E7%B4%B9%E4%BB%8B%E3%81%99%E3%82%8B%E3%81%AE%E3%81%A7%E3%81%9C%E3%81%B2%E3%81%94%E6%B4%BB%E7%94%A8%E3%81%8F%E3%81%A0%E3%81%95%E3%81%84%E3%80%82  
<br>
https://web-dev.tech/front-end/javascript/accordion/
