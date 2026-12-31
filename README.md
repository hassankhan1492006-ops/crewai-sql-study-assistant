# CrewAI SQL Study Assistant (2-Agent System + Custom Tool)

A sequential Multi-Agent System built with **CrewAI** and **Google Gemini API** in Google Colab.

## Architecture
1. **Tutor Agent (`coach`):** Uses a custom `@tool` (`search_study_notes`) to look up local SQL notes and explain concepts in simple bullet points.
2. **Quiz Master Agent (`quiz_maker`):** Automatically receives the tutor's output via `context=[explain_task]` and generates 3 MCQs with an Answer Key.

## Tech Stack
- Python 3
- CrewAI (`Agent`, `Task`, `Crew`, `Process.sequential`, `@tool`)
- Google Gemini API (`gemini-3.1-flash-lite`)
- Google Colab

## How to Run
1. Install CrewAI: `!pip install -q crewai`
2. Add your Gemini API key in Colab Secrets (for example as `GEMINI_API_KEY`).
3. Run the notebook (uses `await my_crew.kickoff_async()` to work smoothly inside Colab's async event loop).
