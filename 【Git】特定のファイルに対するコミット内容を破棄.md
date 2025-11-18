# 特定ファイルだけ過去の状態に戻す方法

## コミットし、push済のファイル（マージ前）を修正前に戻す方法
```cmd
# 最新コミットから該当ファイルだけを取り出して復元
# HEAD~1は、1つ前のコミット状態に戻す意味。2つ前ならHEAD~2などにする。
git checkout HEAD~1 -- frontend/hoge/hoge.ts

# その後、この変更をコミット（addは自動でされている場合もあるので必要であれば実行）
git add frontend/hoge/hoge.ts
git commit -m "hoge.tsを一つ前の状態に戻した。"
```

## 特定のコミットIDを指定してファイルを戻す方法
```cmd
# 例: コミットID abc1234 の時点の hoge.ts に戻す
git checkout abc1234 -- frontend/hoge/hoge.ts

# ↑フルハッシュでも短縮ハッシュでもOK
# git checkout a3f5c8d -- frontend/hoge/hoge.ts
# git checkout a3f5c8d1e9f2b4a -- frontend/hoge/hoge.ts

# 以下コミット手順は上記と同様
# コミットIDはVSCODEの、ソース管理 > グラフ > 該当コミットを右クリック > コミットIDのコピー、で取得可能
# もしくは、下記コマンドで取得可能

# コミット履歴を見る
git log --oneline

# 特定ファイルの履歴を見る
git log --oneline frontend/hoge/hoge.ts
```