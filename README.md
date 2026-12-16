# Deeplearning-CyberSecurity-assignment

To run this code:
1. Copy `.env.example` file to `.env` (`cp .env.example .env`; alternatives: `copy .env.example .env` in CMD or `Copy-Item .env.example .env` in PowerShell; fill in any required values in `.env`).
2. After that do `docker compose up` (alternatives: `docker compose up -d`, `docker compose up --build`, or `docker-compose up`).
3. When that is run, in the terminal there are two links shown: copy and paste that into your browser and select `2pratictical.ipynb`.
4. To stop it when finished, run `docker compose down` (alternatives: `docker compose stop`, `docker compose down -v`, or `docker-compose down`).