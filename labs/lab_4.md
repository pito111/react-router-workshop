# Lab 4: Add database

## 1. Install DB related packages

```
npm i @libsql/client drizzle-orm
npm i -D drizzle-kit
```

## 2. .env file

 Create `.env` file in your project root with this line:
 ```
 DATABASE_URL=database.sqlite3
 ```

## 3. SQL schema via TypeScript

Create `app/services/schemas/urls.schema.server.ts` file with following content:

```ts
import { sql } from "drizzle-orm"
import { sqliteTable, text, integer } from "drizzle-orm/sqlite-core"

export const urls = sqliteTable("urls", {
  id: integer("id").primaryKey(),
  shortUrl: text("shortUrl").notNull().unique(),
  url: text("url").notNull(),
  createdAt: text("createdAt")
    .notNull()
    .default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text("updatedAt")
    .notNull()
    .default(sql`CURRENT_TIMESTAMP`),
})
```

## 4. DB config - initialize the database client

Create `app/services/db.config.server.ts` file with following contents:

```ts
import { createClient, type Client } from "@libsql/client";
import { drizzle } from "drizzle-orm/libsql";

import * as schema from "./schemas/urls.schema.server";

/**
 * Cache the database connection in development. This avoids creating a new connection on every HMR
 * update.
 */
const globalForDb = globalThis as unknown as {
  client: Client | undefined;
};

const client =
  globalForDb.client ?? createClient({ url: `file:${process.env.DATABASE_URL!}` });
if (process.env.NODE_ENV !== "production") globalForDb.client = client;

export const db = drizzle(client, { schema });
```

## 5. Drizzle config - for drizzle-kit cli tool

Create `drizzle.config.ts` in the root of the project:

```ts
import { type Config } from "drizzle-kit";

export default {
  schema: "./app/services/schemas",
  dialect: "sqlite",
  dbCredentials: {
    url: `file:${process.env.DATABASE_URL!}`,
  },
} satisfies Config;
```

## 6. package.json scripts

Add these `drizzle-kit` scripts to your package.json:

```json
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:push": "drizzle-kit push",
    "db:pull": "drizzle-kit pull",
    "db:studio": "drizzle-kit studio"
```

## Tasks
- Run `npm run db:generate` and `npm run db:migrate`
- Replace mocked DB methods implementation with real database queries
- Inspect database via `npm run db:studio` or [SQLite Viewer](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer)

## Go to [Hints](hints/lab_4_hints.md)
