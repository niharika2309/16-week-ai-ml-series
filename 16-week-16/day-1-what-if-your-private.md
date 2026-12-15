# Week 16, Day 1 - What if your private data never had to leave your laptop?

*December 9, 2026 · [Originally published on Substack](https://niharikabatra.substack.com/p/week-16-day-1-what-if-your-private)*

We’ve spent the last 15 weeks understanding how AI works, from the basics of machine learning to LLMs, RAG, agents, guardrails, and designing AI systems.

For our final week, I want to explore something a little different.

What if you could use AI without sending your data to ChatGPT, Claude, or any other cloud-based service?

Think about the information you share with AI tools every day.

An email you’re trying to rewrite. A document you want to summarize. A piece of code you’re debugging. Maybe even a file containing customer information.

Most of the time, we focus on what AI can do with that information. But have we thought about where that information goes?

That’s where local AI comes in.

---

**The Use Case: Protect Your Data Before Using AI**

Let’s take a simple example.

You want to ask an AI tool to rewrite an internal email. The email contains a client’s name, their email address, and some confidential project details.

You could manually remove all that information before pasting it into ChatGPT.

But what if a tool could do that for you?

Privacy Hook, an open-source tool by Abhishek Rai (Founder of ), does exactly this.

It sits between your clipboard and your AI tool. Before you paste something, it scans the text for sensitive information and replaces it with safe placeholders. For example:

![](../assets/images/16-week-16/fd4d6c2c-35c3-4832-8904-df98f8626fff.png)

Now you can share the masked version with an AI tool without exposing the original details.

It can detect email addresses, phone numbers, API keys, credit card numbers, IP addresses, and other sensitive patterns.

You can also define your own keywords.

---

**Why Is This Local AI?**

Here’s the interesting part.

Privacy Hook doesn’t need to send your text to another server to identify sensitive information.

It runs directly on your machine.

There is no cloud API, no account to create, and no external service required for the masking process.

You don’t even need a powerful GPU or a language model to get started.

> This is an important distinction: not every AI-related problem needs an LLM.

Sometimes, a small local tool that solves one specific problem is all you need.

---

**Try It Yourself**

You can explore the project on GitHub:

[Privacy Hook — GitHub Repository](https://github.com/abhishek085/nokast-privacy-masker)  
⭐Star this repo if you like the idea of privacy hook running locally on your laptop.⁠

If you have Python installed, you can try it with:

```bash
git clone https://github.com/abhishek085/nokast-privacy-masker.git
cd nokast-privacy-masker
pip install -e .
echo "Email jane@corp.com" | privacy-masker mask
```

The tool replaces the email address with a placeholder before you use the text elsewhere.

---

**One Thing to Take Away**

We’ve learned how to build AI systems that retrieve information, make decisions, use tools, and generate responses.

But building a good AI system isn’t just about making it intelligent.

It’s also about deciding what information it should access, what it should retain, and what should never leave your machine.

And that’s a good place to start our final week.

> This week, we’re exploring seven practical applications of local AI — tools that run on your own machine, reduce dependence on cloud services, and show us how AI can fit into everyday workflows.

Tomorrow, let’s look at something interesting: a reading journal that automatically captures and organizes what you read, without you having to write a single note.

See you tomorrow!
