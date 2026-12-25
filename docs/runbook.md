# Runbook

## Start locally / Локално стартиране

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload --port 8000
```

## Start with Docker / Стартиране с Docker

```bash
docker build -t notes-api:0.3.0 .                         # build the image / изграждане
docker run -d --name notes -p 8000:8000 notes-api:0.3.0   # run in the background / стартиране
docker logs -f notes                                      # logs (Ctrl+C to exit) / логове
docker inspect --format '{{.State.Health.Status}}' notes  # should be: healthy
docker stop notes && docker rm notes                      # stop and remove / спиране
```

## Start with Docker Compose / Стартиране с Docker Compose

Runs the app together with PostgreSQL; notes survive restarts. / Приложението заедно с PostgreSQL; бележките оцеляват при рестарт.

```bash
cp .env.example .env            # then set your own password / после сменете паролата
docker compose up -d --build    # build and start / изграждане и стартиране
docker compose ps               # both should be healthy / и двете трябва да са healthy
docker compose logs -f app      # logs (Ctrl+C to exit) / логове
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB" -c "SELECT * FROM notes"'
docker compose down             # stop, keep the data / спиране, данните остават
docker compose down -v          # stop and DELETE the data / спиране и ИЗТРИВАНЕ на данните
```

## Check that it works / Проверка, че работи

```bash
curl -s http://127.0.0.1:8000/health    # {"status":"ok"}
curl -s http://127.0.0.1:8000/ready     # {"status":"ready"}
curl -s http://127.0.0.1:8000/version   # {"version":"0.1.0"}
```

Interactive API docs: open http://127.0.0.1:8000/docs. / Документация на API: http://127.0.0.1:8000/docs.

## Run the tests / Тестове

```bash
pytest
ruff check .
```

## When something breaks / Когато нещо се счупи

1. Is the process running and listening on the port? / Работи ли процесът и слуша ли на порта?
   `curl -s http://127.0.0.1:8000/health` and check the terminal where `uvicorn` runs for a traceback.
2. Can it reach its storage? / Достига ли базата?
   `curl -s -i http://127.0.0.1:8000/ready` — 503 means check `DATABASE_URL` and that PostgreSQL is up.
3. Did a recent change break it? / Счупи ли го последна промяна?
   `git log --oneline -5`, then `pytest` to find the failing part.
