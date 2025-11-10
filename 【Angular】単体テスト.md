# spec.tsでの単体テスト
基本的にはcomponent.tsに記載した関数に対してのテストを実施していく

## 構造のベストプラクティス
```txt
メインdescribeブロック
   ├─ 変数宣言セクション
   │  ├─ コンポーネント & フィクスチャ
   │  └─ モックオブジェクト
   │
   ├─ beforeEach（セットアップ）
   │  ├─ モック作成
   │  ├─ TestBed設定
   │  └─ コンポーネント作成
   │
   ├─ 基本テスト（コンポーネント作成確認）
   │
   └─ 機能別describeブロック
      ├─ メソッド1のテスト
      │  ├─ 正常系
      │  └─異常系
      ├─ メソッド2のテスト
      └─ メソッド3のテスト

メソッドの内部では下記の順で上から書くとよい。
・ライフサイクルメソッド
・publicメソッド
・privateメソッド
```

## private変数やメソッドの呼び出し方
大前提として、publicメソッド経由では呼び出すことができるが、それ以外の方法を記述する。
```code
// ng例（privateのhogeItemIdList変数を呼び出そうとしているがエラーとなる）
component.hogeItemIdList = [1, 2];

// ok例（一旦componentのデータ型をunknownにし、その後、よく分からないが使いたいデータ型に再度型定義するらしい）
(
  component as unknown as { hogeItemIdList: number[] }
).hogeItemIdList = [1, 2];
```

## 各コードの説明
* fixture.detectChanges();
```txt
fixture.detectChanges()の役割
Angularの変更検知サイクルを手動で実行
コンポーネントの初期化（ngOnInitなど）をトリガー
テンプレートとデータバインディングを更新
書くべきケース vs 書かないケース
✅ 書くべきケース
it('初期化時にジョブポジションを取得すること', () => {
  fixture.detectChanges(); // ngOnInit()を実行するために必要
  
  expect(mockHogeService.getHoge).toHaveBeenCalled();
});
❌ 書かないケース
it('getAllByType - isSetting=trueの場合、設定職位のみが返されること', () => {
  // fixture.detectChanges(); ← 不要
  
  component.dataSource = [...]; // 直接データを設定
  const result = component.getAllByType(true);
  
  expect(result[0].editHoge).toEqual(...);
});
現在のspec.tsの状況
既存のテストを見ると、beforeEachでfixture.detectChanges()を呼んでいません:
beforeEach(async () => {
  // ...
  fixture = TestBed.createComponent(HogeComponent);
  component = fixture.componentInstance;
  // fixture.detectChanges(); ← 呼んでいない
});
これは意図的な設計で、各itで必要に応じて呼ぶスタイルです。
推奨アプローチ（このプロジェクトの場合）
パターン1: ngOnInitや初期化が必要な場合
it('loadHoge - レスポンスデータをdataSourceに正しく変換すること', () => {
  fixture.detectChanges(); // ngOnInit → loadHoge を実行
  
  expect(component.dataSource.length).toBe(2);
});
パターン2: メソッドを直接テストする場合
it('getAllByType - isSetting=trueの場合', () => {
  // fixture.detectChanges(); ← 不要
  
  component.dataSource = [mockData]; // テストデータを直接設定
  const result = component.getAllByType(true);
  
  expect(result).toBeDefined();
});
パターン3: APIエラーをテストする場合
it('loadHoge - エラー発生時', () => {
  spyOn(console, 'error'); // エラーログをスパイ
  mockHogeService.getHoge.and.returnValue(throwError('error'));
  
  fixture.detectChanges(); // ngOnInit → エラー発生
  
  expect(console.error).toHaveBeenCalled();
});
```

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

  // ngOnInitとそこで呼び出される関数で差が無いなら統合すべき
  describe('ngOnInit / loadHoge', () => {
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