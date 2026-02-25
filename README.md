# postalon

Obsidian Vault から技術記事を自動で公開する、Go 製の個人ブログアプリケーション。

Vault 内の指定フォルダに記事を書くだけで、バッチ処理により定期的に Web サイトへ反映される。  
「書く場所」と「公開する場所」を分離し、Obsidian での執筆体験を損なわずに技術発信を行う。

## なぜ作ったか

AI の台頭により、既存プラットフォーム上の技術記事の価値が変化している。Stack Overflow の投稿数が大幅に減少しているように、従来の Q&A サイトやナレッジ共有サービスに記事を置く意味が薄れつつある。

一方で、自分の言葉で技術を整理し発信すること自体の価値は変わらない。普段から Obsidian で技術メモを取っているので、その延長線上で自然に公開できる仕組みを、自分の手で作ることにした。

## 技術スタック

| 領域 | 技術 |
|---|---|
| 言語 | Go |
| HTTP | net/http (標準ライブラリ) |
| テンプレート | html/template (標準ライブラリ) |
| DB | SQLite (github.com/mattn/go-sqlite3) |
| Markdown パース | goldmark (github.com/yuin/goldmark) |
| frontmatter | github.com/adrg/frontmatter |
| ログ | log/slog (標準ライブラリ) |

外部フレームワークへの依存を最小限にし、Go の標準ライブラリを中心に構成している。

## ライセンス

MIT
