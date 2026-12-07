# Week 14, Day 6 – What Happens When the AI Model You Depend On Changes?

*November 30, 2026 · [Originally published on Substack](https://niharikabatra.substack.com/p/week-14-day-6-what-happens-when-the)*

> 🔒 **This is a subscriber-only article on Substack.**
> This page mirrors the free preview — **[read the full article on Substack →](https://niharikabatra.substack.com/p/week-14-day-6-what-happens-when-the)**

Imagine you have built an AI-powered document extraction system.

It works beautifully.

You have tested it, improved your prompts, handled edge cases, and deployed it to production.

Then, one day, you switch to a newer version of the same model.

It is faster, supposedly smarter, and cheaper.

But suddenly:

- Dates are extracted in a different format.
- Some fields that were previously identified correctly are now missing.
- The model returns additional explanations instead of structured JSON.
- A few documents that worked perfectly before start failing.

You did not change your application code.

You only changed the model.

So why did your application break?

![](../assets/images/14-week-14/6fe81364-8d43-4769-ad30-40308f3d6729.jpeg)

This is one of the interesting challenges of building AI systems: your model is not a fixed dependency. It evolves.
