# dockerize-python-app

I dockerize Python apps a lot, so I keep the setup I always end up with in one place. This is that template — a Dockerfile, a compose file, and an example app, so the next one starts from something that already works instead of from scratch.

## What is inside

`Dockerfile` uses a Python 3.12 slim image, installs the requirements, and runs the app with gunicorn — the production server, not the Flask dev server. `docker-compose.yml` builds and runs everything with one command, on port 8000. `app.py` is just an example Flask app with a hello page on `/`, `requirements.txt` holds its dependencies, and `.dockerignore` keeps cache and git files out of the image. There is also a GitHub Actions workflow (`.github/workflows/docker-build.yml`) that builds the image on every push and checks that it answers on port 8000, so the template is verified without a local Docker.

## Quick start

```bash
git clone https://github.com/Battingchart300/dockerize-python-app
cd dockerize-python-app
docker compose up --build
```

Then open http://localhost:8000 — you should see `Hello from Docker!`

Stop with `Ctrl+C`, or `docker compose down`.

## Use it with your own app

1. Replace `app.py` with your app (keep a Flask `app` object in it — gunicorn serves it on port 8000).
2. Put your dependencies in `requirements.txt`.
3. Run `docker compose up --build`.

That is the whole template — no extra setup.

## Tech

Python 3.12, Flask, gunicorn, Docker, Docker Compose. Everything runs locally.

## License

MIT — see [LICENSE](LICENSE).

Made by PTS6845 — https://battingchart300.github.io
