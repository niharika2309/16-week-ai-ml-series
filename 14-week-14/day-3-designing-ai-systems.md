# Week 14, Day 3 – Designing AI Systems Around Uncertainty

*November 27, 2026 · [Originally published on Substack](https://niharikabatra.substack.com/p/week-14-day-3-designing-ai-systems)*

> 🔒 **This is a subscriber-only article on Substack.**
> This page mirrors the free preview — **[read the full article on Substack →](https://niharikabatra.substack.com/p/week-14-day-3-designing-ai-systems)**

Yesterday, we discussed how to decide which parts of a system should use AI, rules, or conventional code.

Today, let’s look at another important aspect of designing AI-native systems.

What happens when the AI is not sure about its answer?

In traditional software, we generally define expected inputs and outputs. If a condition is met, the system follows a predefined path.

AI systems are different.

The same input can sometimes produce different outputs. An AI model might correctly identify a document in one case, struggle with another, or produce an answer that looks convincing but is incorrect.

We cannot design systems assuming the AI will always get things right.

Instead, we need to design around uncertainty.
