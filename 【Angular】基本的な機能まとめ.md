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
