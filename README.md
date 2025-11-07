# titanic-analysis

Node.js data analysis project using the Titanic passenger dataset (`train.csv`).

Computes survival rates, fare statistics, and demographic breakdowns. Implemented twice to compare two I/O approaches.

## Versions

| Commit | Approach | Key API |
|---|---|---|
| v1 | `fs.readFile` — load full file then process | Node.js `fs` module |
| v2 | `readline` streams — process line-by-line | Node.js `readline` + `createReadStream` |

## Statistics computed

- Total and average fares by passenger class
- Total survived vs non-survived
- Survival breakdown by gender
- Survival count for children (age < 18)

## Stack

Node.js — no external dependencies.
