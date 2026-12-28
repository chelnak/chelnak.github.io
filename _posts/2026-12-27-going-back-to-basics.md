---
title: Going back to basics
description: "What does 0x009B mean? A look at binary and hexadecimal through the bits that describe a virtual CPU’s code segment."
date: 2026-12-27
author: Craig Gumbley
byline: Craig
layout: post
permalink: /2026/12/going-back-to-basics.html
categories:
  - Development
tags:
  - Binary
  - Hexadecimal
  - Virtualization
---

One of the things I've learnt from working on lower-level stuff is just how much I don't know.

I've jumped between a few different roles throughout my career and whilst that's exposed me to a lot of interesting technology, I think I've managed to skip over some fairly fundamental stuff along the way.

Which probably goes some way towards explaining why I was sitting in a pub working through exercises in a book aimed at students and new graduates.

<!--more-->

The book was [*Understanding Binary Numbers*](https://books.google.com/books/about/Understanding_Binary_Numbers.html?id=doB3uQEACAAJ) by [Eric Sakk](https://www.morgan.edu/computer-science/faculty-and-staff/eric-sakk). It's a fairly short read and covers binary, octal and hex.

Whilst reading it I got thinking about this line of code from [Interacting with a virtual CPU]({% post_url 2026-10-09-interacting-with-a-virtual-cpu %}).

```rust
code_segment.Anonymous.Attributes = 0x009B; // Present, executable, readable.
```

How did I get from "present, executable, readable" to `0x009B`?

Each hex digit represents four bits, so we can write `0x009B` like this:

```text
   0    0    9    B
0000 0000 1001 1011
```

The lower eight bits (`1001 1011`) tell us quite a bit about the code segment.

| Bit | Description | Value |
|---|---|---|
| 7 | Present | 1 |
| 6–5 | Descriptor privilege level | 00 |
| 4 | Non-system segment (code or data) | 1 |
| 3 | Executable | 1 |
| 2 | Conforming | 0 |
| 1 | Readable | 1 |
| 0 | Accessed | 1 |

Turns out I missed a few things in my comment...

Bit 1 tells us whether we can read the code segment as data. If we clear it, the `B` becomes a `9`.

```text
0000 0000 1001 1001
   0    0    9    9
```

So `0x0099` describes an execute-only code segment. Our virtual CPU was running in real mode though, so changing that bit wouldn't give us the protection we'd get in protected mode.

I think I have a much greater appreciation for some of this stuff now than I did when I first learnt about binary.

I've also realised how long it's been since I sat down with a book and worked through some exercises purely because I was interested in the subject.

I quite enjoyed that.

... although I suppose I've managed to get a blog post out of it.
