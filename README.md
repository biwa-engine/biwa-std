# Biwa Language Standard Library - `std`

Biwa言語の標準ライブラリ`std`。

多くの言語の標準ライブラリ同様の言語機能のコアAPIだけでなく、ノベルゲーム実装のためのAPI群も提供する。

Standard library of Biwa Language `std`.

It provides not only APIs for core language features like general-purpose languages' standard libraries,
but also APIs for implementing visual novel games.

## ドキュメントコメント / Doc comments

公開する項目には `///` (モジュールはファイルの先頭の `//!`) で説明を書く。日本語の段落を先に、同じ内容の英語の段落を後に書く。
説明は std の中で完結させ、リポジトリの `docs/` などを参照しない。実装の経緯や std の開発者向けの注意は、普通のコメント (`//`) に書く。
`biwa doc` (biwadoc) で JSON と Markdown にできる。

Document public items with `///` (and modules with `//!` at the top of the file). Write the Japanese paragraphs first,
followed by English paragraphs with the same content. Keep the documentation self-contained, without referring to the
repository's `docs/` and the like. Put implementation history and notes for std developers in plain comments (`//`).
`biwa doc` (biwadoc) turns it into JSON and Markdown.

## ライセンス / LICENSE

MIT ライセンスです。 [LICENSE](./LICENSE)を参照してください。

MIT Licensed. See [LICENSE](./LICENSE).
