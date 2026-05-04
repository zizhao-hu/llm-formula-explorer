# Formula Intuition Builder

**Theme:** Education / Learning Tool for Students and Outsiders
**One-liner:** Paste any formula from ML, physics, or math, and get an interactive visualization with scrub sliders for each parameter plus a plain-language breakdown of what each term actually does.

## Problem

Students can memorize the attention formula or the Boltzmann distribution without feeling why the terms are structured as they are. Textbooks explain derivations but rarely show "what happens when temperature approaches zero" or "what this collapses to when the prior is flat." That tactile intuition takes months of exposure. Most people never get it.

## The sketch

Input: a formula in LaTeX or plain text (e.g., `softmax(x / T)`). Backend asks Claude to: identify each symbol and its role, generate NumPy/SymPy simulation code over the parameter ranges, describe three boundary cases, and find the formula's "family tree" (what it reduces to, what it generalizes). A sandboxed Python subprocess executes the generated code and returns (x, y) data. Frontend renders a Plotly chart with one slider per free parameter. Scrubbing a slider fires a re-evaluation and re-renders the curve in under 200ms. A collapsible panel below shows the plain-language decomposition and boundary-case callouts.

## Why now

Claude Sonnet generates correct NumPy simulation code for common formulas reliably enough to ship — this was too flaky 18 months ago. Pyodide or a simple subprocess sandbox makes in-browser or near-realtime execution practical without building serious infra. The formula input surface (LaTeX) is well-understood.

## Demo surface

60-second screen recording: type `softmax(x / T)`, sliders appear for each element of x and for T, scrub T from 0.01 to 100, watch the distribution collapse to argmax then flatten to uniform. Side panel reads "T controls how peaked the distribution is — at T→0, the highest logit wins everything."

## Risks / honest take

Code generation fails silently for non-standard or multi-dimensional formulas — Claude produces plausible NumPy that returns wrong numbers, and there is no easy ground-truth check. The happy path (softmax, sigmoid, Bayes) demos beautifully; the long tail is unreliable without a validation layer, which adds real complexity.

## Stack guess

Next.js + TypeScript frontend, Plotly.js for charts, FastAPI + Python subprocess sandbox for code execution, Claude Sonnet 4.6 for formula parsing and code generation.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-05-04. Theme: `education`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
