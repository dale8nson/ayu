# ayu

A Material Design component showcase built with Leptos and WebAssembly, featuring a custom HCT-inspired colour toning algorithm.

> **Status: Early work in progress.** Core components are being built out; colour system and component library are under active development.

## Overview

`ayu` is a Leptos component library and showcase, styled with Tailwind CSS, based on Material Design principles. It demonstrates what's possible when you bring Rust's type safety and WASM's near-native performance to reactive UI development.

A notable feature is a custom colour algorithm that approximates Google's HCT colour space: given an RGB input, it produces darker or lighter tonal variants while preserving the original hue. This powers the card components, which demonstrate the tonal system in action.

## Components

- **Card** — tonal surface with HCT-derived colour variants
- **Button** — Material-styled interactive button
- **Avatar** — user representation component
- **Media** — media display component

## Colour algorithm

Rather than using CSS filters or simple brightness scaling (which shift hue), `ayu` implements a linear-algebra-based approach to tone mapping: RGB values are transformed into a perceptual colour space, the lightness is adjusted, and the result is converted back to RGB — keeping the hue stable across the tonal range. `nalgebra` handles the matrix operations, with `libm` providing portable maths for the WASM target.

## Running

Requires [Trunk](https://trunkrs.dev/) and the `wasm32-unknown-unknown` target:

```bash
rustup target add wasm32-unknown-unknown
cargo install trunk

trunk serve
```

Then open `http://localhost:8080`.

## Built with

- [`leptos`](https://github.com/leptos-rs/leptos) — reactive full-stack framework, compiled to WebAssembly
- [`nalgebra`](https://github.com/dimforge/nalgebra) — linear algebra for the HCT colour space approximation
- [`libm`](https://github.com/rust-lang/libm) — portable maths routines (WASM-compatible)
- Tailwind CSS — utility-first styling
