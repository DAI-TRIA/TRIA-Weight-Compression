# TRIA Weight Compression

**Bit-exact storage research for BF16 model weights**  
[English](#english) · [日本語](#日本語)

This independent research repository is part of the [TRIA project](https://github.com/DAI-TRIA/TRIA-project).

| BF16 study / BF16研究 | Input / 原容量 | Encoded / 記録容量 | Reduction / 削減率 |
| :-- | --: | --: | --: |
| 21 matrix extracts / 21行列の抽出データ | 201,850,880 B | 134,741,651 B | **33.25%** |

**Paper / 論文** · [English PDF](papers/TRIA-BF16-Lossless-Compression-EN.pdf) · [日本語 PDF](papers/TRIA-BF16-Lossless-Compression-JA.pdf)  
**Weight24 & GGUF Pipe** · [Kits and limitations](#experimental-cli-kits) · [実験キットと注意点](#kits-ja)  
**Related research / 関連研究** · [N6 → 6N → Tetra-4D → 6N-5D](https://github.com/DAI-TRIA/TRIA-6N-Architecture)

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

### Experimental CLI kits

- [TRIA-Weight24 Rust 0.1.0 (source and Linux x86-64 binary)](kits/TRIA-Weight24-Rust-0.1.0-Research.zip)
- [TRIA TW24 to GGUF Pipe 0.1.0 (source and Linux x86-64 binary)](kits/TRIA-GGUF-Pipe-0.1.0-Research.zip)

These are research/development candidates, not production-tested releases. Use only trusted files and preserve original data. Each archive includes known limitations, its own SHA-256 manifest and Apache 2.0 license; historical code and binaries are unchanged. User-side validation is requested.

The Weight24 subsequent report accounts for 25 tensor extracts (not 25 full layers): 201,871,360 B to 134,755,081 B (66.75295%), separate from the paper's 21 matrices. Linux independent tests round-tripped 65,536 word patterns plus an odd trailing byte at five block sizes. Yet some payload corruption is not detected: use verify against the original. Oversized block values can create unreadable output; use default 6144. The kit handles raw BF16, not safetensors.

Typical process after extracting binaries or building from Rust source:

```sh
tria-weight24 compress tensor.bf16 tensor.tw24 --block 6144
tria-weight24 verify tensor.bf16 tensor.tw24
tria-weight24 decompress tensor.tw24 recovered.bf16
tria-tw24-to-gguf convert manifest.json output.gguf
tria-tw24-to-gguf inspect output.gguf
```

Use distinct output filenames and a trusted working-copy directory. The GGUF pipe writes v3 BF16 type 30, not quantized GGUF. To obtain a runnable LLM, supply the model's full set of tensors, correct GGUF names and dimension order, architecture metadata, tokenizer and chat template; it does not transform or infer these. The manifest names .tw24 source files and metadata explicitly. Example manifests reference absent weights and are not runnable models. Developer report: four representative tensors, 13,117,440 B decoded, 13,117,920 B GGUF, parser and gguf-py bit-exact. Independent synthetic binary test: 2 tensors, 16 bytes, exact output. llama.cpp inference, Windows and whole-model deployment remain untested. Inspect reads header only. The manifest parser allows external paths and does not reliably reject malformed dimensions, duplicate keys/names or inconsistent alignment. No checksum; validate GGUF against original BF16 independently. Both tools use whole-file memory, not streaming. Read each KNOWN-LIMITATIONS.md before testing.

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

<a id="kits-ja"></a>

### 実験用圧縮・変換キット

- [TRIA-Weight24 Rust 0.1.0（ソース・Linux x86-64実行物）](kits/TRIA-Weight24-Rust-0.1.0-Research.zip)
- [TRIA TW24→GGUF Pipe 0.1.0（ソース・Linux x86-64実行物）](kits/TRIA-GGUF-Pipe-0.1.0-Research.zip)

研究開発候補として配布するもので、製品品質を保証しません。利用者側での検証をお願いします。原コード・実行物は未変更で、既知の制限・SHA-256一覧・Apache 2.0ライセンスを同梱しています。信頼済みファイルの作業コピーを利用し原本を保存してください。

Weight24後続報告では25テンソル抽出（25層全体ではない）201,871,360 B→134,755,081 B（66.75295%）。論文21行列とは別です。独立Linux実行で65,536全語＋奇数末尾を5ブロック長で完全復元。一部の破損を復号で検知できないので、原本とverifyが必須です。過大block値で復号不能になり得るため既定6144を使用。入力は生BF16でありsafetensors直接対応ではありません。

展開後、実行物またはRustビルドしたCLIで以下の手順を試せます。

```sh
tria-weight24 compress tensor.bf16 tensor.tw24 --block 6144
tria-weight24 verify tensor.bf16 tensor.tw24
tria-weight24 decompress tensor.tw24 recovered.bf16
tria-tw24-to-gguf convert manifest.json output.gguf
tria-tw24-to-gguf inspect output.gguf
```

GGUF変換はv3 BF16 type30のみ、量子化なし。動作するLLMにはモデル全テンソル、正しいGGUFテンソル名・次元順・固有メタデータ、トークナイザ、チャットテンプレート等を利用者が用意します。パイプがそれらを自動推定・変換するわけではありません。manifestには.tw24のファイル名とメタデータを記述します。見本の参照重みは非同梱で実行可能なモデルではありません。

既往報告は4代表テンソル・復号13,117,440 B・GGUF13,117,920 Bで独立パーサ/gguf-pyのビット一致。独立小規模実行は2テンソル16 Bの完全一致。llama.cpp推論、Windows、全モデル導入は未検証です。inspectはヘッダ確認だけです。manifestのパスは入力フォルダ内に制限されず、次元、重複名・キーやalignment不整合等の拒否も不十分。必ず信頼済み入力・作業コピー・別名出力を利用してください。チェックサムなしのため原BF16との照合が必要です。全ファイルをメモリ展開する方式でストリーミングではありません。各キットのKNOWN-LIMITATIONS.mdを確認の上お試しください。

## Development and license / 開発・ライセンス

DAI-TRIA supervises the design, goals and final decisions. GPT, Gemini and MUSE are used in parallel throughout research, implementation, criticism, testing, documentation and translation (full vibe coding). The author does not speak English; English text is AI-translated under the author's supervision. AI review is not external peer review.

DAI-TRIAが研究方針・設計・最終判断を担い、GPT・Gemini・MUSEを並列で全面活用するフルバイブコーディングで研究、実装、反証、検証、執筆、翻訳を行っています。著者は英語を扱えないため英文は監修の上AI翻訳によります。AIによる相互検証は外部査読とは異なります。

The original materials in this repository are offered under [Apache License 2.0](LICENSE) only to the extent DAI-TRIA has rights to license them. Third-party model weights, publications, trademarks and other third-party assets retain their respective terms.

本リポジトリの独自成果物はDAI-TRIAが許諾可能な権利範囲でのみApache License 2.0を適用します。第三者モデル・論文・商標等は各権利者の条件に従います。
