# spec.tsでの単体テスト
基本的にはcomponent.tsに記載した関数に対してのテストを実施していく

## テストコードの作成
自動で用意されているspec.tsに下記のように記述していく。
```code
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { HogeComponent } from './hoge.component';
import { HogeService } from '../../services/hoge/hoge.service';
import { provideRouter } from '@angular/router';
import { of } from 'rxjs';
import { HttpResponse, provideHttpClient } from '@angular/common/http';
import { GetHogeResponseModel } from '../../services/hoge/getHoge-response.model';

describe('HogeComponent', () => {
  let component: HogeComponent;
  let fixture: ComponentFixture<HogeComponent>;
  let mockHogeService: jasmine.SpyObj<HogeService>;

  beforeEach(async () => {
    // HogeServiceのモック作成
    mockHogeService = jasmine.createSpyObj('HogeService', [
      'getHoge', // service.tsに記載されている関数をここに書く
      'postHoge',
    ]);

    // デフォルトのモックレスポンスを設定
    const mockResponse: GetHogeResponseModel = {
      hogeMngId: 1,
      hogeList: [
        {
          hogeRankId: 1,
          hogeName: 'ほげ１',
          hogeFlg: true,
          hogeSortOrder: 1,
        },
      ],
    };

    // .and.returnValueとは、それより左の関数（getHoge）が呼ばれたら（カッコ）内の指定した値を返すという設定
    // Junitでいうwhenのようなもの
    mockHogeService.getHoge.and.returnValue(
      // この場合、Httpステータスが200、bodyがmockResponseで設定した値が返る
      of(new HttpResponse({ status: 200, body: mockResponse }))
    );

    await TestBed.configureTestingModule({
      imports: [HogeComponent],
      providers: [
        { provide: HogeService, useValue: mockHogeService },
        provideRouter([]),
        provideHttpClient(),
      ],
    }).compileComponents();

    fixture = TestBed.createComponent(HogeComponent);
    component = fixture.componentInstance;
  });

  it('HogeComponentが作成されること', () => {
    expect(component).toBeTruthy();
  });

  describe('ngOnInit', () => {
    it('初期化時にほげを取得すること', () => {
      // Act: コンポーネントを初期化
      fixture.detectChanges();

      // Assert: getHogeが呼び出されたこと
      // 今回の場合、fiscalYearはサービスで固定値で決まっていた
      expect(mockHogeService.getHoge).toHaveBeenCalledWith({
        fiscalYear: '2026',
      });
    });

    it('取得したデータがdataSourceに正しく設定されること', () => {
      // Act: コンポーネントを初期化
      fixture.detectChanges();

      // Assert: dataSourceが正しく設定されていること
      expect(component.dataSource.length).toBe(2);
      expect(component.dataSource[0].hogeName).toBe('ほげ１');
    });

  });
});

```

## テストコードの実行
package.jsonのscripts内に`"test": "ng test --watch=false --browsers=ChromeHeadless",`を追加し、下記コマンドを実行
```cmd
npm run test
```