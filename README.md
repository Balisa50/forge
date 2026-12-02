# FORGE

A mentored learning platform in which a week of study only counts once it has
been demonstrated.

Live: [forge-ab.vercel.app](https://forge-ab.vercel.app) · Status: in development

## What it does

Each learner follows one of 13 career roadmaps, lasting 12 to 43 weeks, with a
mentor. Before a week is recorded, the platform checks it against the learner's
actual GitHub commits and deployed work, so progress is not self-reported.
Mentors release and approve each week, and learners who finish receive a signed
certificate that an employer can verify.

It also includes a practice engine for the actuarial Exams P and FM, which
generates graded, non-repeating questions with interactive diagrams.

## How it is organised

```
data/roadmaps     the 13 roadmaps and their curated video resources
data/exam-paths   Exam P and Exam FM practice paths
prisma/           database schema and migrations
src/              Next.js application
docs/             design notes
```

## Stack

- Next.js (App Router) and TypeScript
- Prisma and PostgreSQL
- NextAuth v5
- KaTeX for mathematical notation

## Running locally

```bash
npm install
npx prisma migrate dev
npm run dev
```

At minimum, set `DATABASE_URL`, `AUTH_SECRET` and `AUTH_URL`. Optional features
(GitHub verification, email, signed certificates, the AI mentor) read further
variables, which are named where they are used in `src/`.

## Limitations

The platform is still in development. Verification checks that commits and
deployments exist and match the week's tasks; it does not assess the quality of
the work, which is the mentor's role.

## Licence

MIT. See [LICENSE](LICENSE).
