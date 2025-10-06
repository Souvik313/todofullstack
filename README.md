# Permalist

A minimal, full‑stack to‑do list app built with Express, EJS, and PostgreSQL. Add, edit, and delete tasks from a persistent list.

## Features
- **Add tasks**: Create new items
- **Edit tasks**: Inline edit with instant submit
- **Complete/Delete tasks**: Checkbox triggers delete
- **Persistent storage**: PostgreSQL `items` table

## Tech Stack
- **Server**: Node.js, Express, body-parser
- **Views**: EJS templates
- **Database**: PostgreSQL via `pg`
- **Styles**: CSS in `public/styles/main.css`

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 13+

### 1) Clone and install
```bash
cd permalist_project
npm install
```

### 2) Configure database
Create a PostgreSQL database and an `items` table.

Example (psql):
```sql
CREATE DATABASE "To-Do list";
\c "To-Do list"
CREATE TABLE IF NOT EXISTS items (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL
);
```

Update the connection settings in `index.js` if needed:
```js
const db = new pg.Client({
  user: "postgres",
  host: "localhost",
  database: "To-Do list",
  password: "<your-password>",
  port: 5432,
});
```

### 3) Run the app
```bash
node index.js
```
Open `http://localhost:3000` in your browser.

## Project Structure
```
permalist_project/
  index.js                 # Express server & routes
  public/
    styles/main.css        # App styles
    assets/icons/          # UI icons
  views/
    index.ejs              # List UI
    partials/header.ejs    # <head> and <main> open
    partials/footer.ejs    # </main> and footer
  package.json
```

## How It Works
- `GET /` reads all items sorted by `id` and renders `index.ejs`.
- `POST /add` inserts a new item with `title`.
- `POST /edit` updates `title` for the given `id`.
- `POST /delete` removes the item by `id`.

## Scripts
This project uses plain Node to start the server. You can add a start script:
```json
{
  "scripts": {
    "start": "node index.js"
  }
}
```
Then run:
```bash
npm start
```

## Environment Variables (optional)
You can move DB settings to env vars instead of hardcoding:
- `PGUSER`
- `PGHOST`
- `PGDATABASE`
- `PGPASSWORD`
- `PGPORT`

Or load from a `.env` file using a library like `dotenv` and initialize the client accordingly.

## Security Note
The repo currently contains hardcoded DB credentials in `index.js`. Replace them with environment variables before committing to a public repo.

## Future Improvements
- Add validation and error messages in the UI
- Use migrations/seeds (e.g., `queries.sql` or a tool like `node-pg-migrate`)
- Replace in-memory `items` array usage and rely solely on DB rows
- Add unit and integration tests
- Dockerize app and database for easy setup

## License
ISC
