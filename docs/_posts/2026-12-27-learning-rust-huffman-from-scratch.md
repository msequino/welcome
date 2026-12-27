---
layout: post
title: "Learning Rust by writing Huffman from scratch"
date: 2026-12-27
tags:
  - rust
  - learning
  - compression
excerpt: "I wanted to feel what it's like when the compiler owns memory rules, so I wrote RLE and Huffman by hand: Huffman cuts text to 61%, RLE doubles it."
---

**TL;DR** I wanted to work with a language where the compiler manages and constrains memory, so I wrote a file compressor in Rust, by hand, with an agent allowed to review but not to write code. About ten hours over six weekends. Huffman shrinks a Markdown file to 61% of its size, gzip to 46%, and RLE makes it twice as big.

**Code:** [GitHub](https://github.com/msequino/file-compression/tree/develop) (the work is on the `develop` branch).

## The problem, and why it mattered

After years on the JVM, memory is something I never think about: the garbage collector does. I was curious about the other end, a language that manages memory for you *and* constrains how you use it, and makes you prove at compile time who owns what. That's Rust.

Reading about ownership is easy. Feeling it takes a real case, with real data structures and real bytes. File compression fits: a recursive tree, bit-level writing, and a binary file format that must be read back exactly. Small enough to finish, hard enough that the borrow checker has something to say.

## My role and the constraints

- **Solo, by hand.** The repo has an `AGENTS.md` whose first rule is: don't create, modify or delete Rust code. Not even to fix an obvious bug, not even `cargo fmt`. The agent can review, explain which Rust concept is involved, give hints in steps (concept first, then direction, code only if I ask) and open GitHub issues. The typing is mine. In the [football app post]({{ site.baseurl }}{% post_url 2026-12-17-calcetto-app-built-like-at-work %}) an agent wrote almost all the code; here the point is the opposite.
- **Time: one or two hours on weekends**, plus the odd evening. About ten hours in all, from mid-November to late December.
- **Simplify where it doesn't teach.** I cut corners on purpose to keep moving, and I name each of them below.

The tool is a CLI:

```
file-compression <input_file> <output_file> <compress|decompress> <rle|huffman>
```

## How I built it, and what I didn't choose

### Two algorithms at opposite ends

- **RLE (run-length encoding)**: `AAABBCCCC` becomes `3A 2B 4C`. One byte for the count, one for the value. The count is a single byte on purpose, so a run longer than 255 is split into more pairs: simpler format, a little waste on very long runs.
- **Huffman**: count how often each character appears, give short bit codes to frequent characters and long ones to rare characters, write the bits.

### Strategy as a struct of function pointers, not a trait

Coming from Java, my reflex was an interface with two implementations. I went lighter: a struct holding two function pointers, one to compress and one to decompress, plus a display name. Each algorithm module exposes a `build()` that fills it.

```rust
pub struct CompressionContext {
    compression_strategy: fn(&str) -> Result<Vec<u8>, &'static str>,
    decompression_strategy: fn(&[u8]) -> Result<String, &'static str>,
    display_strategy: &'static str,
}
```

The alternative is a `Codec` trait with `Box<dyn Codec>`, picked at runtime. Performance is the same: both are an indirect call. For two stateless algorithms the struct is simpler. The trait wins as soon as an algorithm needs parameters (an LZ77 window size, say), because a plain `fn` can't carry state, and because the name would live in the type instead of in a separate string. So: right for today, and the first thing to change when a third algorithm arrives.

### A real file format for Huffman

RLE output describes itself: pairs of bytes. Huffman's doesn't: without the tree, the bits mean nothing. So the compressed file starts with a fixed 29-byte header:

| Bytes | Content |
|-------|---------|
| 0–3   | magic number `MANU` (yes, my name) |
| 4     | format version, `0x01` |
| 5–12  | size of the serialized tree (u64, little-endian) |
| 13–20 | number of valid bits in the payload |
| 21–28 | original size |

Then the tree, then the payload. The magic number lets the decompressor refuse a file that isn't ours. The version leaves room to change the format. "Valid bits" is needed because the last byte is almost never full: without it, the padding zeros would decode as extra characters.

The tree is written pre-order: `1` for an internal node followed by its two children, `0` for a leaf followed by its character in UTF-8. So the decompressor has to know how long a UTF-8 character is from its first byte: a good excuse to actually learn how UTF-8 works.

### Where ownership showed up

The Huffman tree is the textbook recursive type:

```rust
enum NodeKind {
    Leaf(char),
    Internal(Box<Node>, Box<Node>),
}
```

In Java you write `Node left, right` and never think about it. In Rust a type can't contain itself directly, because the compiler needs to know its size, so the children go in a `Box`. The tree is built from a `BinaryHeap` (a max-heap, so the ordering is reversed to pop the least frequent node first), and each pop *moves* a node out of the heap into its new parent. No clones, no reference counting: every node has exactly one owner at any time. That's when ownership stopped feeling like a rule and started describing the data.

## How it turned out

Both algorithms round-trip byte for byte, and 31 unit tests pass. On a Markdown file of 8,719 bytes (one of my own posts), against `gzip`:

| Algorithm | Output | Size vs original |
|-----------|--------|------------------|
| RLE       | 17,018 bytes | 195% |
| Huffman   | 5,314 bytes  | 61%  |
| gzip      | 4,047 bytes  | 46%  |

RLE **doubles** the file. In prose almost no character repeats right after itself, so most runs have length 1 and every byte becomes two. RLE is great on flat-color images, terrible on text. Seeing that number taught me more than any explanation.

Huffman saves 39%, and gzip still beats it, because gzip runs Huffman *on top of* LZ77, which first replaces repeated strings with back-references. Huffman alone knows that `e` is common. It has no idea that `the` keeps coming back.

## What went wrong

- **My first Huffman decompression tests were copies of the RLE ones.** `decompress(&[3, b'A', 2, b'B'])` makes no sense for a format that starts with a header, so 8 tests were red. I rewrote them against the real format; the suite is green again.
- **Same input, different output.** Nodes are compared by frequency only, and frequencies come from a `HashMap`, whose iteration order Rust randomizes on purpose. With ties, the tree changes between runs: I compressed the same file three times and got three different files. All of them decompress correctly, because the tree travels in the file, but non-deterministic output makes testing and caching harder. A tie-breaker on the character fixes it.

## What's next

Three simplifications I made to keep moving, and that I'll fix next:

- **Bytes instead of text.** Input is read into a `String`, so a binary file fails with "stream did not contain valid UTF-8". Rust makes you separate "guaranteed UTF-8 text" from "any bytes", and a compressor should work on `&[u8]`.
- **Streaming.** The whole file is loaded in memory. Reading and writing in chunks is the change that matters most for real files.
- **Typed errors.** Errors are `&'static str` codes like `"MAGIC_NUMBER_NOT_VALID"`. An error enum with `From` conversions would let `?` do the work and let callers match on the error instead of comparing strings.

## What I'm taking home

1. **Writing the code yourself is slower, and that's the point.** With the football app I was learning a process. Here I'm learning a language, and a language goes in through the fingers.
2. **Measure before you believe.** "RLE compresses" is true on paper. On my text it doubled the file.
3. **Rust makes you write down what Java lets you assume**: who owns a node, how big a type is, whether a byte sequence is really text.
