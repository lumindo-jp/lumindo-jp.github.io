# Lumindo（ルミンド）ホームページ

孤独・孤立への取り組みの価値を見える化する、Lumindoのホームページです。

## 構成

- `index.html` … ページ本体（HTML・CSS・JavaScriptをこの1ファイルにまとめています）

## 更新のしかた

1. `index.html` を編集する
2. `main` ブランチにコミットして push する
3. GitHub Pages が自動で公開し直し、1〜2分ほどで https://ponjuice1026.github.io/lumindo/ に反映される

## よく変える箇所

- 文章：`<main>` の中の各 `<section>`（課題・事業・メンバー・連絡先）
- 色：`<style>` 冒頭の `:root` にある `--ink`（紺）、`--gentian`（青紫）、`--lumen`（黄）など
- 連絡先メール：`mailto:` の行と、その下のアドレス表示の2か所
