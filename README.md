<div align="center">
  <img src="./assets/emn-lab.svg" alt="EMN90909 — personal lab banner" width="100%">

  <br>

  <p>
    <strong>Founder @Noethric.</strong>
    Breaking things, fixing them, and calling it a lab.
  </p>

  <p>
    <sub>16 · Nairobi, Kenya · systems / compilers / data / experiments</sub>
  </p>

  <p>
    <a href="https://noethric.xyz">Noethric</a>
    ·
    <a href="https://github.com/EMN90909/Noqeri">Noqeri</a>
    ·
    <a href="https://github.com/EMN90909/Sthen">Sthen</a>
    ·
    <a href="https://github.com/EMN90909/NoeSQL">NoeSQL</a>
  </p>
</div>

---

## Now

I'm building **Noqeri** — a programming language and compiler ecosystem I'm developing from the language layer up.

The goal is not to make another wrapper around existing tooling. I'm interested in the parts underneath the application:

**language → compiler → IR → runtime → data → AI**

Noqeri is the center of that work.

---

## The work

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Noqeri

A statically typed general-purpose language with a compact syntax and explicit systems control.

**The interesting part**

- NIR and a path toward a Noqeri-owned compiler
- Leash ownership / memory-safety work
- LLVM AOT
- deterministic effect work with REV
- native web, database and data tooling
- self-hosting experiments

→ **[Explore Noqeri](https://github.com/EMN90909/Noqeri)**

</td>
<td width="50%" valign="top">

### ∆ Sthen

Noqeri-native ternary inference and model-format infrastructure.

Sthen focuses on the low-level compute/runtime layer while keeping qualification and performance claims explicit.

→ **[Explore Sthen](https://github.com/EMN90909/Sthen)**

</td>
</tr>

<tr>
<td width="50%" valign="top">

### ◇ SthenLM

The higher-level training, architecture and reasoning layer built on Sthen + Noqeri.

The ecosystem is deliberately separated so kernels, model formats and reasoning systems don't become one giant codebase.

→ **[Explore SthenLM](https://github.com/EMN90909/SthenLM)**

</td>
<td width="50%" valign="top">

### ◫ NoeSQL / NoeQL

A native Noqeri-authored database project with SQL and NoeQL, plus work around document, graph, vector, KV and time-series data.

→ **[Explore NoeSQL](https://github.com/EMN90909/NoeSQL)**

</td>
</tr>
</table>

---

## The ecosystem

~~~
                         ┌───────────────┐
                         │    Noqeri     │
                         │ language +    │
                         │ compiler      │
                         └───────┬───────┘
                                 │
             ┌───────────────────┼───────────────────┐
             │                   │                   │
             ▼                   ▼                   ▼
        ┌─────────┐        ┌─────────┐         ┌─────────┐
        │  Sthen  │        │  NoeSQL │         │ NoqeriOS│
        │ compute │        │  data   │         │   OS    │
        └────┬────┘        └─────────┘         └─────────┘
             │
             ▼
        ┌──────────┐
        │ SthenLM  │
        │ training │
        │ reasoning│
        └──────────┘
~~~

Some of the smaller pieces are public too:

**[NoeQLx](https://github.com/EMN90909/NoeQLx)** · **[noqeri-cli](https://github.com/EMN90909/noqeri-cli)** · **[noqeri-crypto](https://github.com/EMN90909/noqeri-crypto)**

---

## What I like building

I tend to gravitate toward problems that sit underneath the interface:

- programming languages
- compilers and intermediate representations
- memory and execution models
- deterministic systems
- databases and data formats
- AI / model infrastructure
- operating systems and low-level tooling

The common thread is simple:

> **What happens if I build the layer myself?**

---

## A little about me

I'm Emmanuel, a developer from Kenya.

Most of my work starts as a question that probably should have stayed a question.

Then I make a repository.

Then it becomes a compiler.

---

## Find me

- **Noethric:** https://noethric.xyz
- **GitHub:** https://github.com/EMN90909
- **Noqeri:** https://github.com/EMN90909/Noqeri

<div align="center">
  <sub>Built in Nairobi. Still experimenting.</sub>
</div>
