---
layout: post
title: "Learning Rust by writing Huffman from scratch. The agent isn't allowed to touch the code."
date: 2026-12-18
tags:
  - rust
  - learning
  - compression
  - ai-assisted-development
excerpt: "A CLI that compresses files with RLE and Huffman, written by hand to learn Rust. Huffman beats RLE, gzip beats both, and there's still a list of things to fix."
---

In my [last post]({{ site.baseurl }}{% post_url 2026-12-17-calcetto-app-built-like-at-work %}) an agent wrote almost all the code and I owned the decisions. This project is the exact opposite. It's a small command-line tool that compresses and decompresses files, and the repo has an `AGENTS.md` whose first rule is: **don't create, modify or delete Rust code**. Not even to fix an obvious bug. Not even `cargo fmt`.

The reason is simple. I come from the JVM (Java, Scala) and I want to actually learn Rust, not to have Rust. If an agent writes the borrow-checker-friendly version for me, I learn nothing. So here the agent can review, explain which Rust concept is involved, give hints in steps (concept first, then direction, code only if I ask) and open GitHub issues. The typing is mine.

The code is on GitHub: [msequino/file-compression](https://github.com/msequino/file-compression/tree/develop) (the work lives on the `develop` branch).

## What it does

```
file-compression <input_file> <output_file> <compress|decompress> <rle|huffman>
```

Two algorithms, as different as they get:

- **RLE (run-length encoding)**: `AAABBCCCC` becomes `3A 2B 4C`. One byte for the count, one for the value, so a run can be at most 255 long, then it starts a new pair.
- **Huffman**: count how often each character appears, give short bit codes to frequent characters and long ones to rare characters, and write the bits.

## Technical choices

### A strategy pattern without traits

Coming from Java, my reflex was an interface with two implementations. In Rust I ended up with something lighter: a struct holding two **function pointers**.

```rust
type CompressionStrategy = fn(input: &str) -> Result<Vec<u8>, &'static str>;
type DecompressionStrategy = fn(input: &[u8]) -> Result<String, &'static str>;

pub struct CompressionContext {
    compression_strategy: CompressionStrategy,
    decompression_strategy: DecompressionStrategy,
    display_strategy: &'static str,
}
```

Each algorithm module exposes a `build()` that fills the struct with its own `compress` and `decompress`. No trait, no `Box<dyn ...>`, no generics. For two stateless algorithms that's enough, and it made me understand that in Rust a plain `fn` is already a value you can pass around. If an algorithm ever needs state (a dictionary, a window size), a trait will be the honest choice.

### A real file format for Huffman

RLE output is self-describing: pairs of bytes, done. Huffman isn't: without the tree, the bits mean nothing. So the compressed file has a fixed 29-byte header:

| Bytes | Content |
|-------|---------|
| 0–3   | magic number `MANU` (yes, my name) |
| 4     | format version, `0x01` |
| 5–12  | size of the serialized tree (u64, little-endian) |
| 13–20 | number of valid bits in the payload |
| 21–28 | original size |

Then the tree, then the payload. The magic number lets the decompressor refuse a file that isn't ours, the version leaves room to change the format later, and "valid bits" is needed because the last byte is almost never full: without it, the padding zeros would be decoded as extra characters.

The tree is serialized pre-order: `1` for an internal node followed by its two children, `0` for a leaf followed by the character in UTF-8. That means the decompressor has to know how long a UTF-8 character is from its first byte, which was a nice excuse to actually read how UTF-8 works.

### Ownership, where it showed up

The Huffman tree is the textbook recursive structure:

```rust
enum NodeKind {
    Leaf(char),
    Internal(Box<Node>, Box<Node>),
}
```

In Java you write `Node left, right` and never think about it. In Rust a type can't contain itself directly, because the compiler needs to know its size, so the children go in a `Box`. The tree is built with a `BinaryHeap` (a max-heap, so `Ord` on the node is reversed to pop the least frequent first), and each pop moves the node out of the heap into its new parent. No clones, no reference counting: every node has exactly one owner at any time. That's the moment ownership stopped feeling like a rule and started feeling like a description of the data.

### Errors as values

Every step returns a `Result`. Errors are `&'static str` codes like `"HEADER_LENGTH_NOT_VALID"` or `"MAGIC_NUMBER_NOT_VALID"`, and `main` maps them to process exit codes through an enum. It's the simplest thing that works. It's also the first thing I'd change: a proper error enum would let the caller match on the error instead of comparing strings.

## Does it compress?

I ran it on the Markdown file of my previous post (8,719 bytes, plain ASCII), and compared it with `gzip`:

| Algorithm | Output | Ratio |
|-----------|--------|-------|
| RLE       | 17,018 bytes | 195% |
| Huffman   | 5,314 bytes  | 61%  |
| gzip      | 4,047 bytes  | 46%  |

Both round-trip byte for byte. And yes, RLE **doubles** the file. On normal text almost no character repeats right after itself, so most runs have length 1 and every byte becomes two. RLE is great on images with flat colors, terrible on prose. Seeing that number was more useful than any explanation of it.

Huffman saves 39%, and gzip still beats it, because gzip does Huffman *on top of* LZ77, which first replaces repeated strings with back-references. Huffman alone only knows that `e` is common. It has no idea that `the` keeps coming back.

## What's still wrong

This is a learning project, so here's the honest list:

- **Huffman decompression has no unit tests of its own.** The first ones I wrote were a copy of the RLE tests (`decompress(&[3, b'A', 2, b'B'])` makes no sense for a format with a header), so 8 of them were red. I commented them out: the suite is green now (25 tests), but only because those checks are gone. Huffman decompression is covered by the round-trip tests, which compress and decompress the same input and compare. Proper tests on the header and the tree (wrong magic number, truncated file) are still to write.
- **Only text files.** The input is read into a `String`, so a binary file fails with "stream did not contain valid UTF-8". Compression should work on bytes, not characters. That's the next refactor.
- **Same input, different output.** Nodes are compared by frequency only, and the frequencies come from a `HashMap`, whose iteration order is random in Rust on purpose. With ties, the tree changes from run to run. I compressed the same file three times and got three different files. They all decompress correctly, because the tree is in the file, but non-deterministic output makes testing and caching harder. The fix is a tie-breaker on the character.
- **One `read()` call** to load the file for decompression. `read()` doesn't promise to fill the buffer, and clippy flags it as an error. `read_to_end` or `fs::read` is the right call.

None of these is a mystery. They're all in the review notes, and fixing them by hand is the point.

## What I'm taking home

1. **Writing the code yourself is slower, and that's the feature.** In the football app I was learning a process. Here I'm learning a language, and a language goes in through the fingers.
2. **An agent works well as a reviewer with rules.** Telling it what it *can't* do was more useful than telling it what to do.
3. **Measure before you believe.** "RLE compresses" is true on paper. On my text it made the file twice as big.
4. **Rust makes you write down what Java lets you assume**: who owns a node, how big a type is, what happens when a read fails.

Next steps: work on bytes instead of strings, real tests for Huffman decompression, deterministic trees. And maybe LZ77, to see how close I can get to gzip.
