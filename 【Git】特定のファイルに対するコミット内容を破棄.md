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