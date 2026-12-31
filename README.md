# minbpe.blood

A port of Andrej Karpathy's [minbpe](https://github.com/karpathy/minbpe) to [Blood](https://github.com/anomalyco/blood), based on the Mojo port [minbpe.mojo](https://github.com/dorjeduck/minbpe.mojo).

`minbpe` implements the Byte Pair Encoding (BPE) algorithm commonly used in LLM tokenization. See the [original project](https://github.com/karpathy/minbpe) for a full explanation.

> **Note**: Blood is pre-alpha and changes without backward compatibility. This port is written for Blood 0.0.28.

## Available tokenizers

- **BasicTokenizer**: the simplest implementation of BPE, running directly on the bytes of the text.
- **RegexTokenizer**: splits the text with a regex pattern first, so that no merge crosses category boundaries (letters, numbers, punctuation), as GPT-2 and GPT-4 do. It also handles special tokens. The splitting uses Blood's own `regex` package.
- **GPT4Tokenizer**: to be implemented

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

## Tests

```sh
blood test
```

The tests train both tokenizers on the text of Taylor Swift's Wikipedia page and check that the merges are the same as those learned by `minbpe.mojo`.

If linking fails on macOS with `library not found for -lSystem`, another Clang comes before Apple's on your `PATH`. Set `BLOOD_CC=/usr/bin/clang`.

## Benchmark

```sh
blood run --release benchmarks.main   # writes benchmarks/results/blood.json
```

The workload is the one from `minbpe.mojo`: train a 512 token vocabulary on `tests/taylorswift.txt` (186 KB), then encode and decode the same text. Each figure is the mean of 10 timed rounds after 2 warmup rounds, in seconds.

| | Mojo | Blood | Blood vs Mojo |
|---|---:|---:|---:|
| Basic — training | 0.2390 | 0.1279 | 1.87x |
| Basic — encoding | 0.2838 | 0.1876 | 1.51x |
| Basic — decoding | 0.0011 | 0.0006 | 1.94x |
| Basic — total | 0.5239 | 0.3161 | 1.66x |
| Regex — training | 0.2966 | 0.2038 | 1.46x |
| Regex — encoding | 0.0232 | 0.0077 | 3.01x |
| Regex — decoding | 0.0011 | 0.0007 | 1.58x |
| Regex — total | 0.3209 | 0.2123 | 1.51x |
| Overall | 0.8448 | 0.5283 | 1.60x |

Measured on a MacBook Pro (Apple M2 Pro, 16 GB, macOS 27.3.1) with Blood 0.0.28 and `minbpe.mojo` at `f6d325c` (Mojo 1.0). The algorithm is the same, but the data structures are not: this port stores token ids in 32 bits instead of 64 and counts pairs directly in Blood's insertion-ordered `Map`. The regex engines differ too: `minbpe.mojo` calls Python's `regex`. So this compares two programs, not two languages.

## License

MIT
