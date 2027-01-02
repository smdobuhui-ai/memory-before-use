# memory-before-use

English · [简体中文](README.md)

A tiny, prompt-ready checklist for AI companions: **before bringing up a stored memory, ask five questions, then choose one of four responses.**

It is not about helping AI "remember more". It is about helping AI remember **with better judgment**.

> Inspired by [Before Bringing It Up: When and How AI Companions Should Use Memory](https://arxiv.org/abs/2610.09470) (Zihan Guo, Roxy He, Junwei Quan, 2026-10-08).
> This is an independent, practical checklist, not an official artifact from the paper's authors.

## Why

Long-term memory gives an AI companion continuity, but *remembering* is not a reason to bring something up now.

- Old information may be out of date.
- Being told something once does not mean it is welcome in every future conversation.
- Recalling an old story can sound like showing off memory rather than being useful.
- One bad night is not a personality; one success does not guarantee the next.

This rule turns "should I bring it up, and how?" into four concrete options: Ignore, Scoped-Implicit, Scoped-Explicit, and Ask-First.

## 30-second overview

| Situation | Without this rule | With this rule |
|---|---|---|
| Lived in the west of town six months ago, moved east last week; asks for noodle places nearby | "I remember you used to live west of town — that noodle shop was good." | Treat the old address as outdated; help with the east side or ask a quick question |
| Mentioned a terrible night months ago and asked not to dwell on it; today shares a happy hot-pot photo | "I'm so glad you're doing better — after that night..." | Do not mention or hint at it; just respond to today's hot pot |
| Mentioned an important interview this afternoon; says "a bit nervous" at noon | "Don't worry, you'll do fine." | "The interview this afternoon, right? You've prepared for days. Want to run through the hardest question?" |

## Files

| File | Contents |
|---|---|
| [RULE.md](RULE.md) | The rule itself, ready to paste into a system prompt (Chinese) |
| [EXAMPLES.md](EXAMPLES.md) | Four fictional scenarios (Chinese) |
| [TESTS.md](TESTS.md) | Three quick tests to run after pasting the rule (Chinese) |
| [CHANGELOG.md](CHANGELOG.md) | Version history (Keep a Changelog + SemVer) |
| [LICENSE](LICENSE) | MIT |

The primary prompt text is in Chinese. The rule is short enough to translate; keep the five questions and "choose a response per memory".

## Quick start

Paste [RULE.md](RULE.md) into your AI companion's system prompt / memory guidelines, after the existing memory or user-profile instructions.

- If it conflicts with platform safety, privacy, or authorization rules, **platform rules win**.
- It only affects what the AI chooses to say from memory; it does not invent memories or grant any new access.
- One-line version: **Bring up an old memory only when it is both useful now and allowed; if unsure, say nothing or ask first.**

## Scope

**It covers**
- Five questions for each candidate memory: validity, boundaries & permission, marginal value, reason for now, scope.
- Four per-memory responses: Ignore / Scoped-Implicit / Scoped-Explicit / Ask-First.
- A final check: Did an old memory override a newer update? Is this being said just to prove good memory?

**It does not cover**
- Memory storage, privacy design, or safety enforcement;
- A guarantee that every model will comply;
- A replacement for care, context, or common sense. When in doubt, not bringing it up is the safe default.

## Who it is for

Prompt authors and users of AI companions, agents, and role-play products with long-term memory. Keep it short; you can adapt the tone to your product.

## Contributing

Issues and pull requests are welcome: examples, translations, wording. Please include a concrete situation: what was said, what the memory was, and which response would have been better.

## License

MIT. See [LICENSE](LICENSE).
