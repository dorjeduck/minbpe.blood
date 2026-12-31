# minbpe.blood

A port of Andrej Karpathy's [minbpe](https://github.com/karpathy/minbpe) to [Blood](https://github.com/anomalyco/blood), based on the Mojo port [minbpe.mojo](https://github.com/dorjeduck/minbpe.mojo).

`minbpe` implements the Byte Pair Encoding (BPE) algorithm commonly used in LLM tokenization. See the [original project](https://github.com/karpathy/minbpe) for a full explanation.

Each tokenizer comes in two versions that give the same results:

- **Simple version** (`BasicTokenizer`, `RegexTokenizer`, `GPT4Tokenizer`): stays close to the original code.
- **Fast version** (`FastBasicTokenizer`, `FastRegexTokenizer`, `FastGPT4Tokenizer`): optimized for speed.

What the fast version does differently:

- Token pairs are counted in a hash table written for this purpose, not in Blood's standard `Map`.
- Training counts all pairs once and then only corrects the counts that a merge changes, instead of counting everything again.
- `FastBasicTokenizer` encodes the same way: it counts the pairs of the text once and goes through the merges in the order learned, instead of looking up all pairs again after every merge.
- A merge changes the list of token ids in place instead of building a new one.
- `RegexTokenizer` splits the text into many small pieces. For training, `FastRegexTokenizer` keeps them all in one long list instead of one list per piece.
- The vocabulary is a list, not a `Map`.

> **Note**: Blood is pre-alpha and changes without backward compatibility. This port is written for Blood 0.0.28.

## Available tokenizers

- **BasicTokenizer**: the simplest implementation of BPE, running directly on the bytes of the text.
- **RegexTokenizer**: splits the text with a regex pattern first, so that no merge crosses category boundaries (letters, numbers, punctuation), as GPT-2 and GPT-4 do. It also handles special tokens. The splitting uses Blood's own `regex` package.
- **GPT4Tokenizer**: a light wrapper around the RegexTokenizer that reproduces the tokenization of GPT-4 (`cl100k_base` in [tiktoken](https://github.com/openai/tiktoken)). It is pretrained: it reads the merges from OpenAI's vocabulary file and cannot be trained or saved.
- **FastBasicTokenizer**, **FastRegexTokenizer**, **FastGPT4Tokenizer**: the same three tokenizers with the same functions, optimized for speed.

## Quick start

The [quick start](https://github.com/karpathy/minbpe?tab=readme-ov-file#quick-start) example from `minbpe`:

```rust
pub fn main() fails { std.sys.IoError, minbpe.VocabTooLarge, minbpe.UnknownToken } {
    provide { std.sys.Host } {
        let text = "aaabdaaabac"

        let tokenizer = minbpe.BasicTokenizer.new()
        tokenizer.train(text, 256 + 3)? // 256 are the byte tokens, then do 3 merges
        std.sys.Stdio.write_out("${tokenizer.encode(text)}\n")?
        // [258, 100, 258, 97, 99]

        std.sys.Stdio.write_out("${tokenizer.decode([258, 100, 258, 97, 99])?}\n")?
        // aaabdaaabac

        tokenizer.save("toy")?
        // writes toy.model (for loading)
    }
}
```

GPT-4's tokenizer needs OpenAI's vocabulary file (1.7 MB), which is not part of this repository:

```sh
curl -fLO https://openaipublic.blob.core.windows.net/encodings/cl100k_base.tiktoken
shasum -a 256 cl100k_base.tiktoken
# 223921b76ee99bde995b7ff738513eef100fb51d18c93597a113bcffe865b2a7
```

```rust
pub fn main() fails { std.sys.IoError, std.Malformed, minbpe.BadModel, minbpe.BadPattern, minbpe.SplitLimitExceeded, minbpe.SpecialTokenFound } {
    provide { std.sys.Host } {
        let tokenizer = minbpe.GPT4Tokenizer.from_file("cl100k_base.tiktoken")?

        let ids = tokenizer.encode("hello world!!!? (안녕하세요!) lol123 😉", .All)?
        std.sys.Stdio.write_out("${ids}\n")?
        // [15339, 1917, 12340, 30, 320, 31495, 230, 75265, 243, 92245, 16715, 28509, 4513, 57037]
    }
}
```

## Tests

```sh
blood test
```

The tests train both tokenizers on the text of Taylor Swift's Wikipedia page and check that the merges are the same as those learned by `minbpe.mojo`, and that the fast versions give the same results. If `cl100k_base.tiktoken` is in the root of the repository, they also check `GPT4Tokenizer` against ids from `tiktoken` and `FastGPT4Tokenizer` against `GPT4Tokenizer`; without the file those two tests check nothing.

If linking fails on macOS with `library not found for -lSystem`, another Clang comes before Apple's on your `PATH`. Set `BLOOD_CC=/usr/bin/clang`.

## Benchmark

```sh
blood run --release benchmarks.main   # writes benchmarks/results/blood.json and blood_fast.json
```

This needs `cl100k_base.tiktoken` in the root of the repository.

Training a 512-token vocabulary on `tests/taylorswift.txt` (186 KB), then encoding and decoding the same text.

`minbpe.mojo` splits the text with Python's `regex`, because Mojo's standard library has no regex module. This call takes about 14 ms of its Regex training, Regex encoding and GPT-4 encoding. It also fetches the GPT-4 tokens one by one from Python's `tiktoken`, which makes its startup slower.

Median of five runs:

| Simple version | Mojo (ms) | Blood (ms) | Blood vs Mojo |
|---|---:|---:|---:|
| Basic — training | 274.7 | 250.6 | 1.10x |
| Basic — encoding | 287.0 | 278.3 | 1.03x |
| Basic — decoding | 1.06 | 1.17 | 0.90x |
| Regex — training | 964.0 | 532.9 | 1.81x |
| Regex — encoding | 60.6 | 21.9 | 2.77x |
| Regex — decoding | 1.05 | 1.24 | 0.85x |
| GPT-4 — startup | 150.0 | 139.9 | 1.07x |
| GPT-4 — encoding | 66.8 | 24.5 | 2.73x |
| GPT-4 — decoding | 1.17 | 0.98 | 1.18x |

| Fast version | Mojo (ms) | Blood (ms) | Blood vs Mojo |
|---|---:|---:|---:|
| Basic — training | 28.1 | 23.4 | 1.20x |
| Basic — encoding | 25.9 | 20.9 | 1.24x |
| Basic — decoding | 0.39 | 0.67 | 0.58x |
| Regex — training | 57.2 | 36.8 | 1.55x |
| Regex — encoding | 17.3 | 4.83 | 3.58x |
| Regex — decoding | 0.39 | 0.57 | 0.69x |
| GPT-4 — startup | 95.9 | 27.9 | 3.43x |
| GPT-4 — encoding | 18.0 | 5.30 | 3.40x |
| GPT-4 — decoding | 0.50 | 0.48 | 1.05x |

![Time per step, Mojo and Blood](benchmarks/results/comparison.svg)

MacBook Pro (M2 Pro, 16 GB), macOS 27.3.1, Blood 0.0.28, `minbpe.mojo` at `d07ddae` (Mojo 1.3).

## License

MIT
