# TechReview Backend

Node.js 22 + Express 5 API foundation using PostgreSQL and the `pg` driver.

## Local setup

```bash
cp .env.example .env
npm install
npm run db:migrate
npm run dev
```

The migration creates the schema from Step 1 of `tech-spec.md`, enables the
PostgreSQL `ltree` extension, and installs triggers for category paths and
article full-text search.

Health check: `GET http://localhost:5000/api/v1/health`

The database account must be permitted to run `CREATE EXTENSION ltree`.
