---
title: "Lazarus"
tags: ["spirit", "emulation", "programming"]
date: 2026-12-09T19:55:17+01:00
type: post
---
> Then when Jesus came, he found that [Lazarus] had lain in the grave four days already. […] I am the resurrection, and the life: he that believeth in me, though he were dead, yet shall he live. […] And when he thus had spoken, he cried with a loud voice, Lazarus, come forth. And he that was dead came forth, bound hand and foot with graveclothes: and his face was bound about with a napkin.
>
> <cite>John 11:17, 25, 43-44</cite>

- ![](img/background-mario.png)
- ![](img/background-dk.png)
{.fluent}

- ![](img/nestest-error.png)
- ![](img/nestest-ok.png)
{.fluent}

```
implied instruction tests
-------------------------
03Eh - INX/DEX/INY/DEY did something bad
03Fh - INY/DEY messed up overflow or carry
040h - INX/DEX messed up overflow or carry
041h - TAY did something bad (changed wrong regs, messed up flags)
042h - TAX did something bad (changed wrong regs, messed up flags)
043h - TYA did something bad (changed wrong regs, messed up flags)
044h - TXA did something bad (changed wrong regs, messed up flags)
045h - TXS didn't set flags right, or TSX touched flags and it shouldn't have
```

```diff-rust
 // Transfer X to stack pointer
 pub fn txs(&mut self, _: Option<u16>) -> u8 {
     self.sp = self.x;
-     self.p.set_zn(self.sp);
     0
 }
```

[TXS](https://www.masswerk.at/6502/6502_instruction_set.html#TXS)

<!--
- [Pointer problems](https://github.com/jsmolka/spirit/commit/7e595b454f4a1697d17876e535560d0288ead62f)
  - [Proudly declared it an non-issue](https://www.smolka.dev/posts/christmas-spirit#into-the-unknown)
-->
