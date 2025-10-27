# spec.tsでの単体テスト
基本的にはcomponent.tsに記載した関数に対してのテストを実施していく

## テストコードの作成
自動で用意されているspec.tsに下記のように記述していく。
```code
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HogeComponent } from './hoge.component';
import { HogeService } from '../../services/hoge/hoge.service';
import { provideRouter } from '@angular/router';

describe('HogeComponent', () => {
  let component: HogeComponent;
  let fixture: ComponentFixture<HogeComponent>;
  let mockHogeService: jasmine.SpyObj<HogeService>;

  beforeEach(async () => {
    // HogeServiceのモック作成
    mockHogeService = jasmine.createSpyObj('HogeService', [
      'getHoge',
    ]);

    await TestBed.configureTestingModule({
      imports: [HogeComponent],
      providers: [
        { provide: HogeService, useValue: mockHogeService },
        provideRouter([]),
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(HogeComponent);
    component = fixture.componentInstance;
  });

  it('HogeComponentが作成されること', () => {
    expect(component).toBeTruthy();
  });
});

```

## テストコードの実行
package.jsonのscripts内に`"test": "ng test --watch=false --browsers=ChromeHeadless",`を追加し、下記コマンドを実行
```cmd
npm run test
```