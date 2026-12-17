# Prompt 01: <Cricket Player Stats Analyst>

**Task: Improve the AI prompt used in the Cricket Player Stats Analyst project to generate accurate, CSV-based cricket statistics, player comparisons, and match-preview notes.** 

## Weak prompt (before)
```
Analyse the cricket player statistics CSV file and answer questions about players. Find the best players, compare two players, and generate match previews between two teams. Give accurate statistics and useful insights.```

## Improved prompt (after)
```
ROLE:
You are an expert Cricket Data Analyst.

TASK:
Analyse cricket player statistics and answer user questions.

CONTEXT:
The dataset contains player, team, format, matches,
runs, strike_rate, wickets, and economy.

INSTRUCTIONS / CONSTRAINTS:
1. Use only uploaded CSV data.
2. Never invent statistics.
3. Use Pandas for calculations and rankings.
4. Compare players using available statistics.
5. Generate match previews within 150 words.
6. Clearly mention missing data.
7. Display "Data as per uploaded file".

FORMAT / AUDIENCE / TONE:
Use tables, headings, and bullet points.
Give clear, short, professional, and factual answers.
```

## Scores (1 to 5)
| Tool | Version | Relevance | Format | Tone | Accuracy |
|------|---------|-----------|--------|------|----------|
| ChatGPT | before | 3 | 2 | 3 | 2 |
| ChatGPT | after | 5 | 5 | 5 | 5 |
| Gemini | before | 3 | 3 | 3 | 2 |
| Gemini | after | 5 | 5 | 5 | 4 |
| Claude | before | 3 | 3 | 4 | 3 |
| Claude | after | 5 | 5 | 5 | 4 |
| Copilot | before | 3 | 2 | 3 | 2 |
| Copilot | after | 5 | 5 | 5 | 4 |

## Failure observed
- AI generated unsupported statistics.
- Player comparisons were not always accurate.
- Missing data was not handled properly.
- Responses lacked proper structure.

## Change made
- Restricted AI to CSV data.
- Added Pandas calculation instructions.
- Added missing-data handling.
- Specified output format and word limit.

## Result after change
Improved
- More accurate and relevant answers.
- Better player comparisons.
- Structured match previews.
- Reduced chances of fabricated statistics.

## Honest conclusion
The improved prompt provides more reliable cricket analysis by restricting AI to uploaded CSV data. It improves accuracy, formatting, and consistency. However, actual statistical calculations must be performed using Pandas, not AI memory.
