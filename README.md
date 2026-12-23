# Smart Study Agent

A research and task agent for students, built with **LangGraph** and **Groq** (`openai/gpt-oss-20b`).

## Tools

| Tool | What it does |
|---|---|
| Tavily Search | Finds recent information with source links |
| Wikipedia | Explains background concepts |
| Calculator | Adds, subtracts, multiplies and divides without `eval()` |
| Date and Time | Gives the current date, time and day for a time zone |
| Notes Manager | Saves, lists, searches and deletes notes |
| Study Planner (custom) | Shares topics over a number of days |

## How it works

```mermaid
graph LR
    START --> chatbot
    chatbot -->|needs a tool| tools
    tools --> chatbot
    chatbot -->|done| END
```

## How to run

1. Open `study_agent_beginner.ipynb` in Google Colab.
2. Get an API key from [Groq](https://console.groq.com) and [Tavily](https://tavily.com).
3. In Colab Secrets, add `GROQ_API_KEY` and `TAVILY_API_KEY`, and allow notebook access.
4. Run the cells from top to bottom.

## Example prompts

```python
ask("Search for the latest news in my field, explain the main concept using Wikipedia, "
    "calculate how many days are left until the end of this month, and save a summary to my notes.")

ask("Show my notes.")
ask("Make a study plan for OOP, Databases and Operating Systems over 6 days.")
ask("What time is it in Europe/London?")
```

## Limitations

- Notes are lost when the Colab runtime restarts.
- Groq's rate limits may require a short wait between prompts.
- The study planner gives one topic per day and does not weigh difficulty.

## Author

Nehal, student at BIIT
