# minbpe.blood

A port of Andrej Karpathy's [minbpe](https://github.com/karpathy/minbpe) to [Blood](https://github.com/anomalyco/blood), based on the Mojo port [minbpe.mojo](https://github.com/dorjeduck/minbpe.mojo).

`minbpe` implements the Byte Pair Encoding (BPE) algorithm commonly used in LLM tokenization. See the [original project](https://github.com/karpathy/minbpe) for a full explanation.

> **Note**: Blood is pre-alpha and changes without backward compatibility. This port is written for Blood 0.0.28.

## Available tokenizers

- **BasicTokenizer**: the simplest implementation of BPE, running directly on the bytes of the text.
- **RegexTokenizer**: to be implemented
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

## Tests

```sh
blood test
```

One test trains on the text of Taylor Swift's Wikipedia page and checks that the merges are the same as those learned by `minbpe.mojo`.

If linking fails on macOS with `library not found for -lSystem`, another Clang comes before Apple's on your `PATH`. Set `BLOOD_CC=/usr/bin/clang`.

## Benchmark

```sh
blood run --release benchmarks.main   # writes benchmarks/results/blood.json
```

The workload is the one from `minbpe.mojo`: train a 512 token vocabulary on `tests/taylorswift.txt` (186 KB), then encode and decode the same text. Each figure is the mean of 10 timed rounds after 2 warmup rounds, in seconds.

| BasicTokenizer | Mojo | Blood | Blood vs Mojo |
|---|---:|---:|---:|
| Training | 0.2394 | 0.1260 | 1.90x |
| Encoding | 0.2832 | 0.1866 | 1.52x |
| Decoding | 0.0012 | 0.0006 | 1.94x |
| Total | 0.5238 | 0.3132 | 1.67x |

Measured on a MacBook Pro (Apple M2 Pro, 16 GB, macOS 27.3.1) with Blood 0.0.28 and `minbpe.mojo` at `f6d325c` (Mojo 1.0). The algorithm is the same, but the data structures are not: this port stores token ids in 32 bits instead of 64 and counts pairs directly in Blood's insertion-ordered `Map`. So this compares two programs, not two languages.

## License

MIT
