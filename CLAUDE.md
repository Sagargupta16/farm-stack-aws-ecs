# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

FARM-stack (FastAPI, React, MongoDB) user and blog CRUD app whose real subject is the delivery pipeline around it: Docker image to ECR to ECS through GitHub Actions. A public sample that is not deployed anywhere.

## Run and check

```
pip install -r requirements.txt
npm --prefix client install
npm --prefix client run build       # writes ../client_build, which FastAPI serves at /
uvicorn main:app --reload --port 8000
python scripts/seed.py              # demo users and posts (idempotent)
```

Or `docker compose up --build`: starts `mongo:9.0`, runs the tests container against it and starts the app on port 8000 only if they pass. The frontend dev server is `npm run dev` in `client/` (port 3000, proxying `/user`, `/blog` and `/health` to port 8000).

CI (`ci.yml`, every push and PR) runs `flake8 .`, `pytest tests/ --cov=. --cov-fail-under=80` against a MongoDB container, and the client build. `deploy.yml` has the same coverage gate; `main.yml` runs its tests non-blocking.

## Not visible in the code

- Both AWS workflows (`deploy.yml`, `main.yml`) are manual and in demo mode: the repo has no variables or secrets, so `DEPLOY_ENABLED` is unset (checked 2026-12-29). `deploy.yml` has live steps (GitHub OIDC, no AWS keys); `main.yml` keeps its AWS steps commented. Turning deployment on creates billable AWS resources, so it waits for his ask.
- CI, `deploy.yml`, `main.yml` and both Dockerfiles install `requirements.lock.txt` with `--require-hashes --only-binary :all:`, not `requirements.txt`. After editing `requirements.txt`, regenerate the lock with the `uv pip compile` command in its header, or CI and the images keep the old pins. The lint tools have their own pair, `requirements-lint.txt` and `requirements-lint.lock.txt`. ESLint, stylelint and Prettier are client devDependencies; never `npm install <pkg>` on the runner.
- README diagrams are orrery specs in `assets/diagrams/*.yaml`, each with its render command in the header. A change to a workflow, `aws/` or the app layering changes the matching spec, and `orrery verify <spec>` fails when an `evidence:` line has moved.
- README screenshots: `npm run screenshots` in `client/` against a running, seeded app (`BASE_URL` overrides `http://localhost:8000`).
- `/docs/` is gitignored, so AWS material lives in `aws/`.

## Gotchas

- The Mongo connection resolves as `MONGODB_URL`, then `config/secrets.yml`, then `mongodb://localhost:27017/blogging`; a missing secrets file only warns. The database name is always `blogging`, whatever path the URL carries.
- Test documents carry a per-run `pytest-xxxx` marker and only those are cleaned up, so new tests use the `new_user` and `new_blog` fixtures. Starlette wants `httpx2` for `TestClient` and warns on `httpx`.
- Keep the Python images on `python:3.14-slim`, not alpine: pymongo publishes no musllinux wheel, so wheels-only installs fail there.
- bcrypt is called directly (passlib is unmaintained and breaks on bcrypt 5). bcrypt rejects passwords over 72 bytes, so `UserIn` validates that and returns 422.

## Rules here

- Exception to the pnpm and uv defaults: this repo uses pip with `requirements.txt`, and npm. Keep them unless the migration is the task.
