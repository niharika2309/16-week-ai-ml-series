# Week 16, Day 6 - Does Every Decision Your AI Agent Make Need a Large Language Model?

*December 14, 2026 · [Originally published on Substack](https://niharikabatra.substack.com/p/week-16-day-6-does-every-decision)*

Over the last few days, we’ve explored different ways local AI can help us protect information, organize thoughts, curate newsletters, and even conduct research.

Yesterday, we looked at a research agent that can search, read, and decide what to do next.

But that brings us to an interesting question.

Does every decision an AI agent makes really need a large language model?

Let’s understand this with an example.

Imagine you’re building an AI research agent.

It searches for information, reads articles, and collects relevant sources. Along the way, it needs to make several decisions:

- Should I search for more information?
- Which tool should I use next?
- Do I have enough information to answer?
- Is this response ready to send?

These are relatively small, specific decisions.

You don’t necessarily need a large model generating paragraphs of text every time the agent has to make one of them.

What if a much smaller model could handle these decisions?

### The Use Case: Make Your AI Agent More Efficient

JevControl is an open-source tool by Abhishek Rai that helps you explore exactly this idea.

![](../assets/images/16-week-16/64aceae3-db02-489f-adfb-834fb720206c.jpeg)

It lets you take an existing AI agent’s execution history and identify the decisions that could potentially be handled by a smaller model.

Here’s how it works:

1\. Import your agent’s execution trace

A trace is simply a record of what happened when your AI agent ran.

You can import traces from tools such as LangSmith, Langfuse, or OpenTelemetry.

2\. Identify the decisions

JevControl examines the execution trace and highlights places where your agent made bounded decisions.

For example, choosing between searching again, reading a URL, or preparing a response.

3\. Select what you want to test

You decide which decisions are suitable for testing with a smaller model.

4\. Compare both approaches

Run the selected decisions using your original model and a smaller local model.

5\. Evaluate the results

Compare things like:

- Speed and latency
- Cost
- Agreement between the models
- Differences in their decisions

The goal is to understand whether a smaller model can handle certain decisions without compromising the quality of your AI system.

### What Makes It Local AI?

JevControl itself is a review and evaluation tool. It doesn’t automatically replace your production agent’s model.

But you can connect it to smaller models running locally through Ollama, LM Studio, or llama.cpp.

This means you can experiment with local models while keeping your imported traces and evaluation workflow on your machine.

And here’s something I find particularly interesting:

You don’t have to change your entire AI architecture to start experimenting with smaller models.

You can identify specific decisions, test them independently, and evaluate whether the change makes sense.

### Try It Yourself

You can get started using Docker:

```
docker run -p 8600:8600 \
  -v jevcontrol-data:/data \
  ghcr.io/abhishek085/jevcontrol:latest
```

Open

http://localhost:8600

.

Navigate to Import and select Preview only on the bundled sample trace (`shopping_agent_run_tree.json`).

You can explore how the tool visualizes an agent’s execution and identifies decisions without setting up your own agent first.

GitHub Repository: [https://github.com/abhishek085/JevControl](https://github.com/abhishek085/JevControl)

### One Thing to Take Away

When we build AI systems, we often focus on finding the most powerful model available.

But a well-designed AI system isn’t necessarily one where the biggest model handles everything.

Some tasks need complex reasoning. Others need a simple classification, a score, or a choice between a few options.

Knowing where to use which model can make an AI system faster, more efficient, and less expensive.

And that brings us to the final day of our series.

Tomorrow, we’ll look at the model behind this idea: what if a model wasn’t designed to generate paragraphs of text, but to make structured decisions instead?
