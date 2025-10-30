# 概要
component.ts内のclassの中において、変数や関数の配置場所のベストプラクティスをここでまとめる

## 推奨される構成
```text
export class SomeComponent implements OnInit {

  // 1. Angularデコレータ付きプロパティ
  @Input() id!: number;
  @Output() updated = new EventEmitter<void>();

  // 2. AngularのDI（inject / constructor）
  private readonly router = inject(Router);
  private readonly service = inject(UserService);
  constructor(private logger: LoggerService) {}

  // 3. コンポーネントの状態（テンプレートで使う変数など）
  private title = 'ユーザー一覧';
  private isLoading = false;

  // 4. ライフサイクルフック
  public ngOnInit(): void {
    this.loadUser();
  }

  // 5. その他のメソッド（public, protected, privateの順で上から書く）
  public updateUser(): void { ... }
  private loadUser(): void { ... }
}
```

## その他メモ
- Interfaceはclassよりも上に書くか、そもそも別ファイルで作成する
```
export interface SampleModel {
  /**
   * サンプル項目１
   */
  sampleItem1: string;

  /**
   * サンプル項目２
   */
  sampleItem2: string;
}
```

- 関数や変数にはpublicやprivateを定義するのがベストプラクティス（HTMLで使用するものはpublic）
