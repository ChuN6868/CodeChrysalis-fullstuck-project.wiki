# URLの文字列を取得する方法
* 概要
  * `http://localhost:4200/department/:code/`のようなURLを例にとる
  * パスパラメータの:codeの値が取得できるのはまた別の機能
  * 今回はパスパラメータ以外の`department`のような文字列もURLから取得できる

## ActivatedRoute
取得にはActivatedRouteを使用する<br>
```code
import { inject } from '@angular/core';
import {ActivatedRoute} from '@angular/router';

~~~

export class HogeComponent {

  private readonly route = inject(ActivatedRoute);

  private ViewUrl(): void {
    const path = this.route.snapshot.url[0]?.path || '';
    console.log(path);
    // 詳細を知りたければ、this.route自体をconsole.logで出力すると分かりやすい
    // URLが階層構造（parentとchildren）になっているならこれでは親のurlは取得できない
    // →this.route.parent?.snapshot.url[0]?.pathで取得できる
  }
}
```