# Prompt Engineering Playground

Two simple chatbot implementations to learn prompt engineering and conversation architecture with Claude.

## What's Inside

**mycliclaudechatbot.ipynb** - A basic multi-turn chatbot that maintains conversation history. Shows how system prompts control bot personality and how Claude remembers context across messages.

**pizza_orderbot.ipynb** - An order-taking bot that follows a workflow (greet → collect order → confirm). Demonstrates how detailed system prompts enforce specific behaviors and manage stateful interactions.

## Quick Start

Install dependencies:
```bash
pip install jupyter anthropic python-dotenv
```

Set up your API key:
- Create a `.env` file in this directory
- Add: `ANTHROPIC_API_KEY=your_key_here`

Run either notebook in Jupyter and start chatting. Type `quit` to exit.

## How It Works

Both bots follow the same pattern:
1. Keep a list of messages (conversation history)
2. Add user input to the list
3. Send the entire list + system prompt to Claude
4. Add Claude's response to the list
5. Repeat

The system prompt controls what the bot does. Simple prompt = friendly chatbot. Detailed prompt = specific workflow bot.

## Example

```
mycliclaudechatbot:
You: Hey, I'm Noel. What should I read?
Claude: Great question! For a 22-year-old into fiction...

pizza_orderbot:
You: What's under 12 dollars?
Claude: Here are options under $12...
```

## Why This Matters

This is foundational. Understanding how prompts shape behavior and how to maintain context in conversations are core skills for building any AI application. From here you can add databases, APIs, multi-agent systems, or deploy to production.

## License

MIT - do whatever you want with it.