---
sidebar_position: 2
slug: /configuration/database-setup
---
# Database Setup

ERD Builder Pro supports two database modes. For a new Self-host installation, use **pure PostgreSQL**.

| Aspect | Pure PostgreSQL | SQLite |
|:---|:---|:---|
| **Used by** | Self-host and Cloud | Desktop and CLI |
| **Authentication** | Local accounts (email + password); Cloud uses SSO | Automatic single-user login |
| **Team Workspace** | Yes (Self-host with a Commercial license) | No |
| **Notifications** | Yes | No |
| **Extra env variables** | `ERD_ENCRYPTION_KEY` | None |
| **Create tables** | `npm run db:push:pg:local` | Automatic |
| **Generate client** | `npm run db:generate:pg:local` | `npm run db:generate:sqlite` |
| **Run from source** | `npm run dev:pg:local` | `npm run dev:desktop` |

Supabase mode is discontinued. If you still use it, see [how to move your data](#mode-supabase).

---

## Prisma 7 + Driver Adapter Architecture

All modes use **Prisma 7** with the *driver-adapter pattern*. Each connection is created with the matching adapter:

| Mode | Adapter | Package |
|:---|:---|:---|
| PostgreSQL | `PrismaPg` | `@prisma/adapter-pg` |
| SQLite | `PrismaBetterSqlite3` | `@prisma/adapter-better-sqlite3` |

The server selects the mode at *runtime*:

- `DATABASE_URL` is empty, starts with `file:`, or ends with `.db` → **SQLite**.
- `DATABASE_URL` starts with `postgresql://` without `SUPABASE_URL` or `VITE_SUPABASE_URL` → **Pure PostgreSQL**.
- Any other database URL, or `SUPABASE_URL`/`VITE_SUPABASE_URL` is set → **Supabase** (discontinued).

There are three Prisma schema files:

| Prisma file | Mode | Table count |
|:---|:---|:---|
| `prisma/schema.pg.prisma` | Pure PostgreSQL | 46 |
| `prisma/schema.prisma` | Supabase (discontinued) | 30 application tables + Supabase `auth` tables |
| `prisma/schema.sqlite.prisma` | SQLite | 49 |

The `DB_VARIANT` variable (`pg`, `supabase`, or `sqlite`) only selects the schema file and migrations folder for Prisma CLI commands. The server still selects the mode from `DATABASE_URL`. The full table structure is in [Database Schema](../database-schema.mdx).

---

## Option A: Pure PostgreSQL (Recommended)

### 1. Prepare the Database
```bash
createdb erd_builder_pro
```

### 2. Configure `.env`
```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/erd_builder_pro"
ERD_ENCRYPTION_KEY="output-of-openssl-rand-hex-32"
```
Leave all `SUPABASE_*` and `VITE_SUPABASE_*` variables empty.

### 3. Create Tables and Run
```bash
npm run dev:pg:local
```
This command runs `db:push:pg:local` (creates or syncs the tables), `db:generate:pg:local`, and then the development server at `http://localhost:3000`.

The default AI providers and models are created automatically when the server starts. `npm run db:seed:pg:local` is still available, but it does not create any account.

Use `npm run db:migrate:pg:local` (`prisma migrate dev`) if you need migration history.

### 4. Create the Administrator Account
Open the app. On an empty database, the **Create administrator account** page appears so you can create the first SuperAdmin.

:::caution
Do not use `admin@local.dev` / `admin123` on Self-host. That combination is only an internal Desktop/CLI credential and is rejected by the Self-host login.
:::

In Docker, the image entrypoint creates the database and tables automatically. See [Deployment](../getting-started/deployment.md#yang-dilakukan-container-saat-start).

---

## Option B: SQLite (Desktop and CLI)

The Desktop app and CLI create and update the SQLite database automatically. You do not need to run any commands. The SQLite database has 49 tables: the PostgreSQL tables without the Web MCP OAuth tables, plus the DB Client tables (`db_accounts`, `db_catalogs`, `db_clients`, `db_client_layouts`, `db_client_queries`, `sql_queries`).

### Running Desktop Mode from Source
```bash
# Create ./data.db
npm run db:push:sqlite

# API on port 3100 + Vite on port 3098
npm run dev:tauri:servers

# Tauri window (requires the Rust toolchain)
npm run dev:tauri
```

- `npm run dev:desktop` runs only the API on port `3100` with `DATABASE_URL=file:./data.db`, ignoring the value in `.env`.
- `npm run dev:desktop:client` runs Vite on port `3098`.
- The built Desktop app uses port `3099`.

`npm run db:seed:sqlite` creates the internal `admin@local.dev` account for Desktop/CLI automatic login. This account is not a credential for Self-host.

---

## Supabase Mode (Discontinued) {/* #mode-supabase */}

:::caution[No longer developed]
Supabase mode gets no new features or fixes, and its code will be removed in a later release. Do not use it for new installations. In version 3.5, file lists and file pages no longer open in this mode.
:::

The server runs in this mode when `SUPABASE_URL` or `VITE_SUPABASE_URL` is set. PostgreSQL mode cannot use the old database directly because the schemas differ. Move your data through a JSON file before you update to the release that removes this mode.

### Moving Your Data to PostgreSQL

1. Back up your Supabase database.
2. Update the old app to version 3.5.10. Exports from earlier versions leave out some ERD details: default values, unique flags, table comments, indexes, check constraints, and `ON DELETE` and `ON UPDATE` rules.
3. Make your account an admin. Run this query in the Supabase **SQL Editor** with your email, then log out and log in again:

   ```sql
   UPDATE auth.users
       SET raw_app_meta_data = raw_app_meta_data || '{"is_super_admin": true}'::jsonb
       WHERE email = 'admin@example.com';
   ```

4. In the same browser, open `/api/guest/export` on your app's address, for example `https://erd.example.com/api/guest/export`, and save the result as a `.json` file.
5. Set up a new installation of version 3.5.10 or later with an empty PostgreSQL database. Leave all `SUPABASE_*` and `VITE_SUPABASE_*` variables empty.
6. Create the SuperAdmin account, open the **Import Data** tab in **Settings → Import & Export Data**, and choose the file. In versions 3.5.10 and 3.5.11, the menu is **Settings → Import Data**.

Each account exports its own data, and the import goes into the account that runs it.

- **Included**: Projects, ERDs, Notes, Flowcharts, Drawings, and AI chats.
- **Not included**: Trash items, version history, public links, comments, and AI configuration.

:::note[Apps on Vercel]
The export fails on Vercel because the database columns it needs are only added when a regular server starts. Run the app with the same configuration through Docker or `npm start`, then export from there.
:::

---

## Quick Script Reference

| Command | Purpose | Schema |
|:---|:---|:---|
| `npm run db:generate:pg:local` | Generate the PostgreSQL Prisma Client | `schema.pg.prisma` |
| `npm run db:push:pg:local` | Create/sync PostgreSQL tables | `schema.pg.prisma` |
| `npm run db:migrate:pg:local` | Create a PostgreSQL migration | `schema.pg.prisma` |
| `npm run db:seed:pg:local` | Seed PostgreSQL data | `schema.pg.prisma` |
| `npm run db:generate:sqlite` | Generate the SQLite Prisma Client | `schema.sqlite.prisma` |
| `npm run db:push:sqlite` | Create `./data.db` | `schema.sqlite.prisma` |
| `npm run db:seed:sqlite` | Seed SQLite | `schema.sqlite.prisma` |
| `npm run dev:pg:local` | Push the schema + run pure PostgreSQL | `schema.pg.prisma` |
| `npm run dev` | Run the server without pushing the schema | from `DATABASE_URL` |
| `npm run dev:desktop` | Run the Desktop-mode API (port 3100) | `schema.sqlite.prisma` |

---

## Common Issues

### Team menu does not appear, or `Teams are available only on a self-hosted server.`
The server is not running in pure PostgreSQL mode. Make sure `DATABASE_URL` starts with `postgresql://` and that neither `SUPABASE_URL` nor `VITE_SUPABASE_URL` is set. Teams also require an active Self-host Commercial license.

### `PrismaClient needs to be constructed with a non-empty, valid PrismaClientOptions`
Prisma 7 requires the `adapter` option; `new PrismaClient()` without arguments fails. Make sure the app uses the matching *driver adapter*.

### Seed or push fails because of the wrong database
Make sure `DATABASE_URL` points to the correct database:
- **SQLite**: `DATABASE_URL=file:./data.db`
- **PostgreSQL**: `DATABASE_URL` in `.env` points to the local database

### Stale `prisma/data.db` file
The `prisma/data.db` file is sometimes created by accident. For Desktop mode from source, use `./data.db` in the project root and delete `prisma/data.db`.
