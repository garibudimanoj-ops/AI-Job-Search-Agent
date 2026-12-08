# AI Job Search Agent

An AI agent that finds real job openings for a given skill and location. It uses an LLM together with the [JSearch API](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch) (via RapidAPI) to fetch live job listings from sources like LinkedIn, Indeed and Glassdoor.

## Features

- Search jobs by **skill** and **location** (for example, "full stack developer in Bengaluru")
- Returns job title, company, location and a direct apply link
- Built as a LangChain tool so the AI agent can call it automatically
- Returns a clear "No jobs found" message instead of inventing fake listings

## How It Works

1. The user asks the agent for jobs (for example, "Find me AI jobs in Bengaluru").
2. The agent calls the `search_jobs` tool with the skill and location.
3. The tool sends a request to the JSearch API and parses the results.
4. The agent presents the real job listings to the user.

## Tech Stack

- Python
- LangChain
- JSearch API (RapidAPI)
- [Your LLM, e.g. Gemini / OpenAI / Claude]
- Jupyter / Google Colab

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Install dependencies**
   ```bash
   pip install requests langchain langchain-core
   ```
   Also install the package for your LLM provider.

3. **Get a RapidAPI key**
   - Sign up at [RapidAPI](https://rapidapi.com)
   - Subscribe to the [JSearch API](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch) (a free plan is available)
   - Copy your API key

4. **Set your API keys as environment variables** (never hard-code them or commit them to GitHub)
   ```bash
   export RAPID_API_KEY="your_rapidapi_key"
   export LLM_API_KEY="your_llm_api_key"
   ```

5. **Run the notebook** and ask the agent for jobs.

## Example

```python
search_jobs.invoke({"skill": "full stack developer", "location": "bengaluru"})
```

Output:

```python
[
  {
    "title": "Java Full-Stack + GenAI",
    "company": "Capco",
    "location": "Bengaluru",
    "apply_link": "https://..."
  }
]
```

## Notes

- This project uses the `/search-v2` endpoint of the JSearch API.
- The free API plan has a monthly request limit.
- Job results come from live data, so they change over time.

## Future Improvements

- Filter by experience level and employment type
- Salary information
- Resume-based job matching
- Web interface

## License

MIT License. Feel free to use and modify.

## Author

[Your Name](https://github.com/<your-username>)
