# minbpe.blood

A port of Andrej Karpathy's [minbpe](https://github.com/karpathy/minbpe) to [Blood](https://github.com/anomalyco/blood), based on the Mojo port [minbpe.mojo](https://github.com/dorjeduck/minbpe.mojo).

`minbpe` implements the Byte Pair Encoding (BPE) algorithm commonly used in LLM tokenization. See the [original project](https://github.com/karpathy/minbpe) for a full explanation.

The algorithm is the same as in the original, but the code is optimized for speed in two places:

- Token pairs are counted in a hash table written for this purpose, not in Blood's standard `Map`.
- `RegexTokenizer` splits the text into many small pieces. For training, they are all kept in one long list instead of one list per piece.

Both ideas come from `minbpe.mojo`.

> **Note**: Blood is pre-alpha and changes without backward compatibility. This port is written for Blood 0.0.28.

## Available tokenizers

- **BasicTokenizer**: the simplest implementation of BPE, running directly on the bytes of the text.
- **RegexTokenizer**: splits the text with a regex pattern first, so that no merge crosses category boundaries (letters, numbers, punctuation), as GPT-2 and GPT-4 do. It also handles special tokens. The splitting uses Blood's own `regex` package.
- **GPT4Tokenizer**: a light wrapper around the RegexTokenizer that reproduces the tokenization of GPT-4 (`cl100k_base` in [tiktoken](https://github.com/openai/tiktoken)). It is pretrained: it reads the merges from OpenAI's vocabulary file and cannot be trained or saved.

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

With the split pattern and special tokens of GPT-4:

```rust
pub fn main() fails { std.sys.IoError, std.Malformed, minbpe.BadPattern, minbpe.SplitLimitExceeded, minbpe.SpecialTokenFound, minbpe.VocabTooLarge } {
    provide { std.sys.Host } {
        let text = std.sys.Fs.read_text("tests/taylorswift.txt")?

        let tokenizer = minbpe.RegexTokenizer.new(minbpe.GPT4_SPLIT_PATTERN)?
        tokenizer.register_special_tokens(minbpe.gpt4_special_tokens())
        tokenizer.train(text, 512)?

        let ids = tokenizer.encode("<|endoftext|>hello world", .All)?
        std.sys.Stdio.write_out("${ids}\n")?
        // [100257, 263, 301, 111, 340, 258, 509]
    }
}
```

The last argument of `encode` says what to do with special tokens in the text: `.All` encodes each as its own id, `.None` treats them as ordinary text and `.NoneRaise` fails.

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

The tests train both tokenizers on the text of Taylor Swift's Wikipedia page and check that the merges are the same as those learned by `minbpe.mojo`. If `cl100k_base.tiktoken` is in the root of the repository, they also check `GPT4Tokenizer` against ids from `tiktoken`; without the file that one test checks nothing.

If linking fails on macOS with `library not found for -lSystem`, another Clang comes before Apple's on your `PATH`. Set `BLOOD_CC=/usr/bin/clang`.

## Benchmark

```sh
blood run --release benchmarks.main   # writes benchmarks/results/blood.json
```

This needs `cl100k_base.tiktoken` in the root of the repository.

Training a 512-token vocabulary on `tests/taylorswift.txt` (186 KB), then encoding and decoding the same text.

`minbpe.mojo` splits the text with Python's `regex`, because Mojo's standard library has no regex module. This call takes most of its encoding time for Regex and GPT-4. It also fetches the GPT-4 tokens one by one from Python's `tiktoken`, which makes its startup slower.

Median of five runs:

| | Mojo (ms) | Blood (ms) | Blood vs Mojo |
|---|---:|---:|---:|
| Basic — training | 71.9 | 78.8 | 0.91x |
| Basic — encoding | 74.7 | 82.2 | 0.91x |
| Basic — decoding | 0.39 | 0.56 | 0.69x |
| Regex — training | 100.6 | 98.2 | 1.02x |
| Regex — encoding | 17.2 | 5.03 | 3.42x |
| Regex — decoding | 0.40 | 0.65 | 0.61x |

| | Mojo (ms) | Blood (ms) | Blood vs Mojo |
|---|---:|---:|---:|
| GPT-4 — startup | 94.9 | 28.9 | 3.29x |
| GPT-4 — encoding | 18.0 | 5.54 | 3.25x |
| GPT-4 — decoding | 0.49 | 0.52 | 0.94x |

![Time per step, Mojo and Blood](benchmarks/results/comparison.svg)

MacBook Pro (M2 Pro, 16 GB), macOS 27.3.1, Blood 0.0.28, `minbpe.mojo` at `74ffe47` (Mojo 1.3).

## License

MIT
