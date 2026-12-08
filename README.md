# Student Health & Wellness Log with Weather Correlation

Desktop JavaFX app for students to track daily wellness metrics and relate them to weather patterns.

## What the app does

- Daily logs for mood, sleep, water intake, exercise, and notes
- User accounts (Sign In / Sign Up)
- Dashboard with trend cards and weather summary
- History table with filtering, pagination, and CSV/PDF export
- Calendar sync via `.ics` export (works with Apple/Google/Outlook calendar import)

## Tech stack

- Java 21 (project compiles with `<release>21`)
- JavaFX 21 (FXML + Controllers)
- MySQL 8 (Docker Compose ready)
- Maven Wrapper (`./mvnw`)

## Quick run

```bash
open -a Docker
cd /Users/illona/Desktop/BeTech/Java/projects/student-health-weather-log
cp .env.example .env   # first run only; then set your own passwords in .env
docker compose up -d
docker compose ps
docker compose logs db --tail=50 | cat
./mvnw clean javafx:run
```

## Database configuration

Credentials are never committed. Copy the template and set your own passwords:

```bash
cp .env.example .env
# edit .env: MYSQL_ROOT_PASSWORD, MYSQL_USER, MYSQL_PASSWORD
```

- Docker Compose reads `.env` and creates a dedicated non-root user (`MYSQL_USER`) with access only to `healthlog_db`.
- The app (`DatabaseConnection`) reads `MYSQL_USER`, `MYSQL_PASSWORD` (and optional `MYSQL_DATABASE`, `DB_HOST`, `DB_PORT`) from environment variables, falling back to the `.env` file in the working directory.
- MySQL is published only on `127.0.0.1:3307`, so it is not reachable from other machines on your network.
- Defaults: host `localhost`, port `3307`, database `healthlog_db`.

If you already have a `healthlog_data` volume from the old root/root setup, the new user is only created on a fresh volume. Reset it (this deletes local data) with `docker compose down -v && docker compose up -d`.

## Login details

- Use demo users from `demo-credentials.txt`, or sign up a new account.
- Sign in requires `email + password`.
- Sign up requires `name + email + password`.

## Calendar sync

- Available from History and Analytics screens.
- Exports an `.ics` file from your wellness entries.
- On macOS, you can open it directly in Calendar from the export confirmation.

## Project docs

- `QUICK_START.md` - full setup + troubleshooting
- `CHANGELOG.md` - recent changes and release notes

## Authors

- Group Six
