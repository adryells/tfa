# TFA · Time to Finish an Anime

**How long would it take to finish a 24-episode series if you watch an hour a day?** At 25 minutes per episode, that’s 10 hours of viewing across 10 days.

TFA combines a React client with a Python GraphQL API. The backend also handles accounts, anime records and requests to correct catalog data.

## Try the calculation

With the API running, open [GraphQL Playground](http://localhost:8000/graphql) and run this mutation against a disposable local database. The calculation can register an unverified title.

```graphql
mutation Estimate {
  CalculateTFA(inputData: {
    title: "Example series"
    numEpisodes: 24
    averageMinutesPerEp: 25.0
    availableHours: 1.0
  }) {
    result { totalHours totalDays daysPredicted }
  }
}
```

| Field | Example | Meaning |
| --- | ---: | --- |
| totalHours | 10 | Episodes × minutes per episode ÷ 60 |
| totalDays | 0.42 | Continuous viewing time in 24-hour days |
| daysPredicted | 10 | Total hours divided by hours available per day |

## Follow a request

1. The [web client](apps/web/src) posts to the [FastAPI router](apps/api/app/services/router.py) at `/graphql`.
2. The [Graphene schema](apps/api/app/services/schema.py) exposes [CalculateTFA](apps/api/app/services/mutation/calculate_tfa.py). The mutation validates the input before passing it to the controller.
3. The [anime controller](apps/api/app/controllers/anime/anime_controller.py) handles registration and computes the estimate. SQLAlchemy provides [database sessions](apps/api/app/database/session.py).

## Local development

Use Python 3.11–3.13, Poetry, PostgreSQL client development headers, Docker Compose, Node.js 22.13+ or 24 and npm. The commands below run only PostgreSQL in Docker. Reserve local port 5432 for this disposable instance. The [Compose file](docker-compose.yml) contains development credentials. Keep it on a trusted development machine.

From the repository root, start PostgreSQL and wait until it accepts connections.

```sh
docker compose up -d db
docker compose exec db pg_isready -U tfa
```

Start the API from the same terminal. The URL below reads the local password from the Compose container and URL-encodes it.

```sh
export TFA_DATABASE_URL="$(docker compose exec -T db printenv POSTGRES_PASSWORD | python3 -c 'import sys, urllib.parse; print("postgresql+psycopg2://tfa:" + urllib.parse.quote(sys.stdin.read().strip(), safe="") + "@127.0.0.1:5432/tfa")')"
export TFA_TESTING=0
cd apps/api
poetry install --no-root
poetry run python -c 'from app.services.schema import graphql_schema; from app.database.session import SessionLocal; from app.database.utils import init_db; init_db(SessionLocal())'
poetry run uvicorn main:app --reload
```

In a second terminal, from the repository root, start the web client.

```sh
cd apps/web
npm ci
VITE_API_URL=http://localhost:8000 npm run dev
```

See [settings](apps/api/app/config/__init__.py) for Redis and MyAnimeList configuration. Compose does not start Redis. Use a local Redis instance for features that depend on it.

## Tests

The [pytest fixtures](apps/api/tests/conftest.py) create and drop databases. Use only the isolated local PostgreSQL instance with a role allowed to create databases. Run from `apps/api`.

```sh
TFA_TESTING=1 poetry run python -m pytest tests
```

Explore the [GraphQL tests](apps/api/tests/graphl_tests) for successful lookups, invalid identifiers and catalog change requests. Stop the local database from the repository root with `docker compose stop db`.
