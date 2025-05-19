# subブランチの変更を強制的にmainブランチにマージ
```bash
git branch | cat
```
```bash
git add . && git commit -m "feat: ヒートマップの表示領域の高さを定数化" && git checkout main && git merge sub --no-ff -m "feat: サブブランチの変更を強制マージ" && git push origin main
```
1. `main`ブランチに切り替え
2. `sub`ブランチの変更を`main`ブランチにマージ
3. 変更をリモートリポジトリにプッシュ
