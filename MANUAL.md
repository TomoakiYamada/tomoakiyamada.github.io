# HP更新マニュアル

このファイルは公開されない（`_config.yml` の `exclude` に登録済み）。

## 更新の手順

1. ソースを編集する
2. 手元で確認する（http://localhost:4000 を開く。終了は Ctrl+C）

   ```bash
   cd ~/Documents/Claude/tomoakiyamada.github.io
   bundle exec jekyll serve -l -H localhost
   ```

3. GitHub に送る

   ```bash
   git add -A
   git commit -m "変更内容"
   git push
   ```

4. 数分待って https://tomoakiyamada.github.io を確認する

- `jekyll build` と `_site` の commit は不要。GitHub がソースから自動でビルドする
- `_config.yml` を変更したら、`jekyll serve` を起動し直す

## どこを編集するか

| 場所 | 内容 |
|---|---|
| `_pages/` | 固定ページ（`about.md` トップ、`ja.md` 略歴・業績、`wp.md` Working Papers） |
| `_publications/` | 論文（1本1ファイル） |
| `_teaching/` | 講義ページと講義資料のPDF |
| `_posts/` | ブログ記事 |
| `_computation/` | 数値計算の資料 |
| `_wp/` | Working Papers のPDF・スライド |
| `files/` | 英文CV（`cv-yamada.pdf`）と論文のデータ |
| `images/` | 画像 |
| `_data/navigation.yml` | 上部メニュー |
| `_config.yml` | サイト全体の設定 |

通常は編集しない：`_includes/`、`_layouts/`、`_sass/`、`assets/`

## 注意

- `permalink` はファイルごとに変える。同じURLが2つあると、片方が表示されなくなる（記事をコピーして作るときに注意）
- PDFへのリンクには `.pdf` まで書く
- ページを一時的に隠すには、先頭の `---` の間に `published: false` を書く
- `googlefff30abfdbe979b6.html` は消さない（Google Search Console の所有者確認用）
