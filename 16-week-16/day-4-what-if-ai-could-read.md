# Week 16, Day 4 - What If AI Could Read Your Newsletters and Find What Matters?

*December 12, 2026 · [Originally published on Substack](https://niharikabatra.substack.com/p/week-16-day-4-what-if-ai-could-read)*

How many newsletters do you subscribe to?

Industry updates, technology newsletters, product announcements, research articles, weekly digests...

You subscribe because you want to stay informed. But eventually, your inbox becomes another place where information piles up.

You don’t have the time to read everything, and important stories often get buried between dozens of emails.

What if AI could do the reading and filtering for you?

### The Use Case: Your Personal Newsletter Curator

LocalizeAI is an open-source application by Abhishek Rai that turns your newsletters into a curated collection of useful information.

![](../assets/images/16-week-16/44e9734d-a656-4e46-8ade-b785df1ed6b4.jpeg)

Here’s how it works:

1.  Fetch: Connect your Gmail and choose which newsletter senders you want to follow.
2.  Extract: A locally running AI model reads the newsletters and extracts individual stories.
3.  Rank: Stories are prioritized using your keywords and source-authority scores.
4.  Organize: Everything is saved in a local DuckDB database.
5.  Create: It can generate LinkedIn and X post drafts from the stories.
6.  Deliver: You can receive curated summaries on WhatsApp.

Imagine opening your dashboard and finding the most relevant stories already separated, summarized, and ready for you to explore.

Instead of reading ten newsletters, you get one organized collection of what matters.

### What Makes It Local AI?

There are a few interesting things happening behind the scenes:

- Local LLM: Ollama runs the language model tasks, including cleaning newsletter content, extracting stories, and generating drafts.
- Local database: DuckDB stores your stories, keywords, and newsletter information on your machine.
- Your rules: You decide which newsletter senders to include and which topics matter to you.

One important distinction: the AI processing and database can run locally, but Gmail access and WhatsApp delivery still depend on their respective external services.

This is local AI as an information curator, helping you filter the constant flow of information instead of adding another place to consume it.

### Try It Yourself

The project requires Node.js, Python, Ollama, and a Google Cloud project for Gmail API access.

Explore the source code and setup instructions here:

GitHub Repository: [https://github.com/abhishek085/localizeai-nokast-app](https://github.com/abhishek085/localizeai-nokast-app)

You can run the backend and frontend locally and connect your own newsletter sources.

---
### One Thing to Take Away

We’ve now seen AI protect our information, capture what we read, and organize our thoughts.

Today, we’re looking at another useful application: deciding what information deserves our attention.

Because sometimes, the problem isn’t that we don’t have enough information.

It’s that we have too much of it.

Tomorrow, let’s take this a step further and explore how a research agent can search the web, read sources, and bring its findings together for us.
