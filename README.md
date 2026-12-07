# JobShield AI

A career move recommender for the Thai job market. You pick the job you have now, and it ranks the five best next jobs for you, showing the wage gap for each one and the skills you would need to learn to get there.

**Live demo:** [jobsume.vercel.app](https://jobsume.vercel.app)

> **About the data:** this is a portfolio project. The recommender runs on a mock dataset I wrote by hand (18 occupations, 46 skills, 119 skill links), not on real Thai labour market data. The `/mechanism` page explains what that dataset can and cannot support.

## How it works

The Python pipeline in `py/` builds everything the app shows:

1. Builds a skill graph from job postings, weighting skill pairs with PPMI (positive pointwise mutual information).
2. Finds the shortest skill path between two jobs with Dijkstra.
3. Ranks candidate next jobs.
4. Computes how central each job is in the graph, and fits an OLS wage line to spot jobs that pay above or below what their skills predict.

The output is one file, `data/artifacts.json`, which the Next.js app reads at runtime.

## Pages and API

| Route | What it shows |
| --- | --- |
| `/` | Overview with a live wage radar |
| `/recommend` | Pick a starting job and see the top five moves |
| `/wage-radar` | Wage scatter plot with the OLS line and a table |
| `/mechanism` | The six pipeline layers, step by step |
| `GET /api/recommend?source=&topN=` | Ranked recommendations |
| `GET /api/occupations`, `GET /api/occupations/[code]` | Occupations with Thai and English labels |
| `GET /api/wage-radar` | Radar rows with wage gap ratios |
| `GET /api/stats`, `GET /api/health` | Dataset counts and a health check |

## Stack

| Layer | Tech |
| --- | --- |
| App | Next.js 16 (App Router), React 19, TypeScript 5, Bun 1.3 |
| UI | Tailwind CSS 4, shadcn/ui on Radix, Motion, next-themes, Recharts |
| Pipeline | Python 3.12 with uv |
| Hosting | Vercel, Singapore region |

## Run it locally

```bash
bun install

# Build the data file (first run, or after changing py/ or data/mock/)
uv run --project py python -m jobshield.data.mock_data
uv run --project py python -m jobshield.cli.build --mock --out data/artifacts.json

bun run dev        # http://localhost:3000
```

Checks:

```bash
bun run typecheck
bun run lint                     # Biome
bun run build
uv run --directory py pytest -q
uv run --directory py ruff check .
```

GitHub Actions runs the Python tests and Ruff, then the Next.js typecheck, lint, build and an API smoke test.

## Deploy

Pushing to `main` deploys to Vercel. To deploy by hand, run `vercel --prod --yes`.

## License

MIT
