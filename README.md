# TRIA Weight Compression

**Bit-exact storage research for BF16 model weights**  
[English](#english) · [日本語](#日本語)

This independent research repository is part of the [TRIA project](https://github.com/DAI-TRIA/TRIA-project).

## English

A BF16 weight is stored in 16 bits: one sign bit, eight exponent bits and seven fraction bits. Rather than quantizing weights or removing information, this study stores the sign and fraction unchanged, and encodes frequent exponent values using a small local table. Less frequent values are retained in an escape tail. A second table encodes that tail; any remaining values are stored exactly and in order.

### What was measured

On 21 selected matrix extracts from a Gemma 4 E4B-derived checkpoint, the reported accounted storage size was **66.75% of the original: a 33.25% reduction** (201,850,880 B to 134,741,651 B). This corresponds to about a 1.50:1 original-to-encoded ratio, at 6,144 words per block. Historical tests report bit-exact reconstruction of valid BF16 words across 25 tensor extracts. The included independent mathematical checker covers all 65,536 BF16 bit patterns and 2,412 abstract escape-sequence cases; it does not rerun the historical Rust benchmark.

The earlier adaptive CLI had three failed round-trip cases. The main historical prototype uses a nominal header in its size accounting, rather than a complete production container. Neither whole-model compression nor deployment/inference performance has been established. Lossless exponent coding is an existing research area (see ZipNN, DFloat11, Huff-LLM and LEXI in the references). This is a preprint candidate, not a claim of priority or universal superiority.

### Papers and reproduction material

- [English paper (PDF)](papers/TRIA-BF16-Lossless-Compression-EN.pdf)
- [Japanese paper (PDF)](papers/TRIA-BF16-Lossless-Compression-JA.pdf)
- [Review-candidate package: editable manuscripts, figures, figure data, evidence ledger and mathematical checker (ZIP)](artifacts/TRIA-BF16-Lossless-Compression-Formal-Preprint-v1.0-Review-Candidate-DAI-TRIA.zip)
- [SHA-256 checksums](SHA256SUMS.txt)

The package contains derived data and an abstract verification fixture, not model weights or complete source logs. After extracting it, run `python repro/check.py` to verify the mathematical fixture (Python 3, standard library). This does not require an LLM or a GPU.

### Compression kit status

A separate Rust kit, TRIA-Weight24 0.1.0, is under review and **not distributed here yet**. Its subsequent report accounts for 25 tensor extracts (not 25 full layers): 201,871,360 B to 134,755,081 B (66.75295%). That is a separate experiment from the paper's 21-matrix figure. The supplied Linux x86-64 binary independently round-tripped all 65,536 bit words plus an odd trailing byte at five tested block sizes. Truncation, extra trailing bytes and invalid magic were rejected. However, the decoder has no checksum: some changed payloads decode successfully, and an oversized block argument can produce an unreadable output. Verification against the original is required; the Windows build was not run and full-model and end-to-end I/O measurements remain unverified. The kit is held back pending corrective tests and release preparation.

## 日本語

BF16の重みは符号1 bit、指数8 bit、仮数7 bitの16 bitで記録されます。本研究では量子化や情報削除をせず、符号・仮数をそのまま保持し、頻出する指数値をブロック内の小さな表で符号化します。表にない値はエスケープ末尾に原値として格納し、第二の表を使ってさらに符号化します。残りは原値を順序通りに保持するため、適正な入力をビット単位で復元できる設計です。

### 実測された内容

Gemma 4 E4B系チェックポイントの21行列抽出では、6,144語ブロックで記録容量**66.75%、33.25%削減**（201,850,880 B→134,741,651 B）と報告されました。原容量／符号化容量は約1.50倍です。既往試験では25テンソル抽出でBF16語の完全一致を報告しています。同梱の独立数学検算は65,536種類の全ビットパターンと2,412件の抽象エスケープ系列を検証しますが、過去のRustベンチを再実行したものではありません。

旧適応CLIには3条件の復号不一致が存在しました。主方式の容量は名目ヘッダを含む会計値で、製品用完全ファイルの測定ではありません。全モデルへの外挿、実機推論・通信性能は未実証です。指数部のエントロピー符号化には既往研究（ZipNN、DFloat11、Huff-LLM、LEXI等）があり、世界初や普遍的優位を主張するものではありません。未投稿・未査読の研究原稿です。

### 論文と再現資料

- [日本語論文（PDF）](papers/TRIA-BF16-Lossless-Compression-JA.pdf)
- [英語論文（PDF）](papers/TRIA-BF16-Lossless-Compression-EN.pdf)
- [編集原稿・図表・証拠台帳・数学検算一式（ZIP）](artifacts/TRIA-BF16-Lossless-Compression-Formal-Preprint-v1.0-Review-Candidate-DAI-TRIA.zip)
- [SHA-256一覧](SHA256SUMS.txt)

ZIPを展開後、Python 3標準ライブラリで `python repro/check.py` を実行すると公開可能な抽象数学検算が行えます。第三者の原本モデル重みや完全な生ログは収録していません。

### 圧縮キットについて

別途Rust版TRIA-Weight24 0.1.0を開発し、**現在は公開前の検査中**です。後続報告は25テンソル抽出（25層全体ではない）を201,871,360 B→134,755,081 B（66.75295%）と算出し、上記論文の21行列とは別の実験です。同梱Linux x86-64実行物では、独立試験で65,536全BF16語＋奇数末尾1 byteを5種のブロック長で完全復元し、不正magic・切断・追記を拒否しました。ただしチェックサムがなく一部の破損を復号時に検出できないこと、過大なブロック引数で復号不能な出力が生成できることも再現されました。原本と照合する検証が必要であり、Windows実行、全モデル及びI/O込み計測は未確認です。修正・回帰試験・配布整備完了までキット本体は収録しません。

## Development and license / 開発・ライセンス

DAI-TRIA supervises the design, goals and final decisions. GPT, Gemini and MUSE are used in parallel throughout research, implementation, criticism, testing, documentation and translation (full vibe coding). The author does not speak English; English text is AI-translated under the author's supervision. AI review is not external peer review.

DAI-TRIAが研究方針・設計・最終判断を担い、GPT・Gemini・MUSEを並列で全面活用するフルバイブコーディングで研究、実装、反証、検証、執筆、翻訳を行っています。著者は英語を扱えないため英文は監修の上AI翻訳によります。AIによる相互検証は外部査読とは異なります。

The original materials in this repository are offered under [Apache License 2.0](LICENSE) only to the extent DAI-TRIA has rights to license them. Third-party model weights, publications, trademarks and other third-party assets retain their respective terms.

本リポジトリの独自成果物はDAI-TRIAが許諾可能な権利範囲でのみApache License 2.0を適用します。第三者モデル・論文・商標等は各権利者の条件に従います。
