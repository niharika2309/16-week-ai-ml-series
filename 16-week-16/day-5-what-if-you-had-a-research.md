# Week 16, Day 5 - What If You Had a Research Assistant That Could Investigate Things for You?

*December 13, 2026 · [Originally published on Substack](https://niharikabatra.substack.com/p/week-16-day-5-what-if-you-had-a-research)*

Have you ever started researching something and ended up with 30 browser tabs open?

Maybe you’re comparing different AI frameworks, exploring a new technology, or trying to understand which approach is better for a particular problem.

You search, open articles, read documentation, compare opinions, and jump between sources.

And after all that, you still have to organize everything into something meaningful.

What if you had an AI assistant that could do this investigation for you?

Not just answer a question, but actually search, read, compare, and bring its findings together.

### The Use Case: An AI Agent That Researches for You

Saiyan ( Research Agent) is an open-source research agent by Abhishek Rai.

![](../assets/images/16-week-16/8066608e-75ca-49d1-801f-b01da3edee05.jpeg)

Unlike a regular chatbot, which primarily responds to the prompt you give it, this agent can take multiple steps to investigate a question.

Here’s what it can do:

1.  Search: Looks for relevant information on the web using SearxNG, with DuckDuckGo as a fallback.
2.  Read: Opens URLs and extracts useful information from web pages and X/Twitter posts.
3.  Investigate: Decides what to search next, which sources to read, and when it has enough information.
4.  Organize: Brings its findings together into useful research outputs.
5.  Create: Can turn research into short notes, LinkedIn posts, or Substack drafts.

It can also connect with Notion for reading and writing, and Google Drive for reading documents.

Imagine asking:

*“Research the latest developments in AI agents. Compare the major approaches and give me a summary of what’s changing.”*

Instead of giving you one immediate response, the agent can search for relevant sources, read them, gather information, and prepare a structured result.

That’s the difference between simply asking AI a question and giving an AI agent a research task.

### What Makes It Interesting?

There are a few things happening behind the scenes:

- Tool calling: The agent can use tools such as web search and URL reading to gather information.
- Agent loops: It can decide what action to take next based on the information it has collected.
- Reasoning bank: It stores accumulated reasoning in a local file so useful context can be retained across research tasks.
- Flexible model choices: You can connect it to Ollama, LM Studio, OpenRouter, or another OpenAI-compatible endpoint.

The interesting part is that you can point it to a model running locally on your machine.

You don’t have to depend on a cloud-hosted LLM for the reasoning and writing stages.

### What Makes It Local AI?

This is a local-first architecture rather than a guarantee that every part of the workflow is offline.

- Local model: Use Ollama or LM Studio to run your language model locally.
- Local search infrastructure: SearxNG can run on your own machine or infrastructure.
- Local storage: Research memory is maintained in a local file.
- Flexible integrations: External services such as Notion, Google Drive, and online search can still be used when enabled.

One important distinction: when an agent searches the public web, it still communicates with search infrastructure and accesses external websites. Local AI means you can keep the model inference and your own research storage on your machine, not that the entire research process is disconnected from the internet.

This is local AI as a research assistant — one that can investigate a topic rather than simply generate an answer.

### Try It Yourself

You can explore the project on GitHub:

Repository: [https://github.com/abhishek085/nokast-research-agent](https://github.com/abhishek085/nokast-research-agent)

Get started with:

```
git clone https://github.com/abhishek085/nokast-research-agent.git

cd nokast-research-agent

cp .env.example .env

# Configure your model endpoint
# and any integrations you want to use

docker compose up
```

You can configure it to use a local Ollama or LM Studio model.

---
### One Thing to Take Away

We’ve now moved from using AI to capture and organize information to using an AI agent that can actively investigate a topic.

And that’s an important shift.

A chatbot waits for your next question. An agent can take a goal, decide what steps are needed, use tools, and work towards completing the task.

Tomorrow, let’s explore a question that becomes important when we start building these agents:

Does every decision an AI agent makes really need a large language model?
