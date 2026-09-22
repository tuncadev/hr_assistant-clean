# HR Assistant

Streamlit application for resume analysis using CrewAI.

## Local configuration

Copy `.env.example` to `.env` and set `OPENAI_API_KEY` to your own active key.
Keep `.env` private. Docker Compose loads it automatically; a non-Docker launch
requires `OPENAI_API_KEY` in the process environment.

Build and start with Docker:

```sh
docker build -t cvanalyzer .
docker compose up -d
```

The application is available on port 8501. Compose refuses to start without
a configured key. On an existing installation, provision the environment key
before restarting or rebuilding. Rotate any previously committed key.

## Generated files

Install JavaScript dependencies with `npm ci` if needed; do not commit
`node_modules`. Uploaded CVs and generated reports belong in local runtime
storage, not Git. The application creates its temporary directories as needed.
CrewAI agent/task configuration under `hr_crew/config` is application source
and remains tracked.

Local secrets, runtime data, and coding-assistant state are excluded from both
Git and Docker build context.
