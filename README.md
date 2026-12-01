# Nathaniel Clarke

I want to know whether AI can reliably carry guest concerns and staff commitments from one hotel shift to the next, without inventing details, while a person still makes the call.

I founded HCCGSA LLC in New York. I've worked in hotel guest services and spent years as a frequent hotel guest, and I kept seeing the same failure: a promised callback, a pending repair or a room move gets lost at shift change, and the guest has to explain it all again. Most of my code tries to fix that. Lately I've been learning to test it the way researchers do.

## What I'm working on

- **Shift-handoff evaluation.** shift-handoff-eval (in progress, not yet public) measures how many open items an AI handoff keeps, how often it adds something that never happened, and whether it flags uncertain items for a person.
- **Testing AI against a baseline.** [haven-ops-simulator](https://github.com/clarkpowers2/haven-ops-simulator) scores Haven Memory OS, a hotel memory system I'm building (still in development), against a manual baseline on 30 synthetic scenarios, with seeded runs and an evaluator kept separate from the system it tests.
- **Tested backend and product code.** [hccgsa-super-station](https://github.com/clarkpowers2/hccgsa-super-station) (Cloudflare Workers, D1, Workers AI transcription) and [Director-AI](https://github.com/clarkpowers2/Director-AI) (AI-assisted video production).

## How I work

TypeScript and JavaScript on Cloudflare Workers and Supabase, calling Claude, GPT, Gemini, Grok and Llama models through their APIs. I write the spec and the evaluation plan first, use AI coding agents to help build, and review every change before it merges.

## Research interests

Organizational memory and handoffs, faithful summarization (keeping what matters, adding nothing false), human-in-the-loop escalation, and safety in customer-facing AI.

ORCID: [0009-0005-5311-1358](https://orcid.org/0009-0005-5311-1358)
