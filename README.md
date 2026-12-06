Hey there 👋 Cybro here.

Let me introduce myself by telling me what I am interested in and what I work on; instead of telling my name again.

I am particularly interested in working at the intersection of AI, systems programming, and security. 

You can find my projects here;
[GitHub](https://github.com/thecybro)  [Clannon Labs](https://github.com/Clannon-Labs)

---

## What I work on/looking forward to working on

- **Systems software**: OS/kernel, bare metal programming etc.. This is the most favorite field of mine; cuz why not?
   I am actively learning to eventually get into building my own OS from scratch.
- **Infrastructure software**: This the field I am actively learning to work at even lower level day-by-day.
   Take devops and containerization & orchestration platforms for example.
   I am working on controlled execution tools and media indexing tools right now.
- **AI Agent infrastructure**: Even though nowadays, I am actively trying to get close to operating system level, I
    have made some interesting projects. They are the top 2 in the projects section below.
    I have built projects related to orchestration, permissioned tool execution and system that persists memory across
    sessions.
- **Applied security**: This is field I want to work on intersection of; with my other interests of and I am actively
  learning towards making that a reality.

Let me just get into the projects I have made without much bs


### [Rupple](https://github.com/thecybro/rupple) or on [crates.io](https://crates.io/crates/rupple)
> Programming language from scratch; with no external library/crate involved (at all, not even for small tasks)

As you might already know that rust's rules and stuff in general frustate people quite a bit and rust is considered a hard language in general, so I started
this language to solve those issues without sacrificing safety/speed.

To be honest, I have learnt quite a bit from it; when I had started it, I was doing so much dumb things, but now this is taking a good shape and I estimate
that in about a month or so; even you could use it; atleast for small to medium complex tasks, but serious work however; it will obviously take years.

---

### [Clannon](https://github.com/Clannon-Labs/Clannon)

A multi-model AI orchestration platform. Client research briefs go in, a team of specialist agents researches them in parallel, every claim gets checked against its source before it reaches the user, and a memory layer carries context forward so the third project with a client doesn't start from zero.

Grew into a full multi-service system: a FastAPI backend, a Next.js frontend streaming a live decision log as the orchestrator works, cross-provider model routing so no single provider's quota or outage can take a run down, and its own release process, specs, and docs.

---

### [Upong](https://github.com/thecybro/Upong) or on [crates.io](https://crates.io/crates/upong)
> A pong game written in rust bevy

I always dreamt of making a game when I was a little kid, so finally I fulfilled that dream and started with a pong game in rust. I am planning to make a quite serious
game in rust bevy later, so that's also the reason I used the game engine bevy here. Which I integrated later tho; I had started it from scratch (except for a small
crate to handle keyboard input/output).

Now I am playing this game almost daily with my friends lmao

### [Vraksha](https://github.com/Clannon-Labs/vraksha)

The security-first agent runtime Clannon's pipeline is built on, distilled into a standalone CLI. Every input passes through a fixed pipeline before a model ever sees it:

```
intake → sanitizer → normalizer → verifier → orchestrator → output filter → delivery
```

ClamAV/YARA scanning, modality-aware sanitization, a small model making the final safety call, and four memory tiers (wiki, semantic, episodic, procedural) with trust ordering so user-authored facts always win. Tools and expert agents self-register through one capability registry — adding a new one is a decorated file, no wiring.

---

### [VibeCheck](https://github.com/thecybro/VibeCheck)

A Chrome extension that filters emotionally harmful content out of your feed using a local NLP model — nothing leaves your machine. A `MutationObserver`-driven content script pulls post text, a local FastAPI service runs a RoBERTa model fine-tuned on GoEmotions, and posts crossing your sensitivity threshold get blurred with a one-click reveal.

## Stack

**Languages:** Rust • C • C++ • Python • TypeScript

**Systems:** Tokio · Axum · Podman · Linux · WebAssembly

**AI/ML:** PyTorch · Hugging Face · FastAPI

## Elsewhere

Most of my work lives across my personal repos and [Clannon Labs](https://github.com/Clannon-Labs).

[View all repositories →](https://github.com/thecybro?tab=repositories)
