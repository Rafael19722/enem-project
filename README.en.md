<h1 align="center">ENEM Simples</h1>

<p align="center">
  Practice tests from 15 years of Brazil's national exam, no sign-up.
</p>

<p align="center">
  <a href="README.md">Português</a> · <strong>English</strong> · <a href="https://enem.rafaelrangelalmeida.com">Open the site</a> · <a href="docs/api.md">Endpoints (Portuguese)</a> · <a href="docs/notas-tecnicas.md">Technical notes (Portuguese)</a>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

![Building a practice test in ENEM Simples](docs/home.png)

ENEM is the exam Brazilian students take to get into university. Pick the subjects, the years and how many questions you want from each. Then answer on the site or download a PDF with the answer key.

The questions come from [api.enem.dev](https://api.enem.dev) and cover 2009 to 2023.

## What you can do

- Mix subjects and years in the same test.
- Answer in **practice** mode, graded after each question, or **exam** mode, graded only at the end.
- See your score by subject and review your answers.
- Download the test as a two-column PDF, with the answer key at the end.
- Close the tab and pick up later in the same browser.

<p align="center">
  <img width="36%" alt="Building a test on a phone" src="docs/home-mobile.png">
  &nbsp;&nbsp;
  <img width="36%" alt="Question with a figure on a phone" src="docs/question-mobile.png">
</p>

## Architecture

```mermaid
flowchart LR
    U["Browser"] -->|pages| V["React on Vercel"]
    U -->|HTTPS| C["Caddy"]
    C --> A["API · NestJS"]
    A --> DB[("PostgreSQL")]
    E["api.enem.dev"] -.->|collected once| DB
    E -->|figures| U
    E -->|PDF figures| A
```

The API and the database run on Docker Compose on a VPS. Only Caddy receives outside traffic.

## Decisions that could have gone another way

<details>
<summary><strong>The exams live in their own database</strong></summary>
<br>

api.enem.dev accepts 10 requests every 10 seconds, and a test with several subjects and years exceeds that by itself. So the questions are collected once and read from PostgreSQL.

</details>

<details>
<summary><strong>No fallback, on purpose</strong></summary>
<br>

If PostgreSQL goes down, the API fails. Falling back to the source would trade a clear outage for intermittent slowness.

</details>

<details>
<summary><strong>The source labels are wrong sometimes</strong></summary>
<br>

In 149 of the 2,749 questions, the given subject does not match the position in the booklet. The draw uses the exam block, inferred by majority, and never the label on the question.

</details>

<details>
<summary><strong>The answer key stays on the server</strong></summary>
<br>

Questions reach the browser without the answer, and the API does the grading. This prevents seeing an answer by accident, but does not stop someone determined to cheat.

</details>

<details>
<summary><strong>Percentage correct, not an official score</strong></summary>
<br>

The real ENEM score depends on per-question parameters that the source does not provide. An estimate would be a made-up number, so the result shows only the percentage.

</details>

## Running it

You need Node 24, pnpm and Docker.

```bash
git clone https://github.com/Rafael19722/enem-project.git
cd enem-project
docker compose up -d
```

Fill the database and start the API. Collection respects the source's limit and takes a few minutes, only the first time:

```bash
cd backend
cp .env.example .env
pnpm install
pnpm run db:ingest
pnpm run start:dev
```

In another terminal, from the project root, start the site:

```bash
cd frontend
cp .env.example .env
pnpm install
pnpm run dev
```

The site opens at http://localhost:5173 and the API at http://localhost:5000. The `.env.example` files are ready for local use.

## Deployment

GitHub Actions runs the lint, the build and the Docker image on every PR. When CI passes on `main`, the VPS deploy happens on its own. The steps are in [`deploy/README.md`](deploy/README.md) (Portuguese).

## What this does not solve

- English-language questions are graded with the answer key of the Spanish question that has the same number. In the PDF, the Spanish one appears instead. [See why](docs/notas-tecnicas.md#limitação-conhecida) (Portuguese).
- Only one test is saved at a time. There is no history or timer.
- Seven questions come from the source without option E.
- The project has no automated tests yet.

## Author

**Rafael Rangel** · [Portfolio](https://portifolio.rafaelrangelalmeida.com/en/#enem) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1/) · [GitHub](https://github.com/Rafael19722)
