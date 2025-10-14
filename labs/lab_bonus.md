# Bonus: How to deploy to Cloudflare

## Requirements
- Minimum NodeJS version: 22.x
- Existing Cloudflare account

## Steps
1. Create empty Cloudflare-based React Router project
2. Login to Cloudflare via wrangler
3. Create D1 database via wrangler
4. Copy files to new project folder
5. Generate Cloudflare & React Router types
6. Pass `env` parameter to `db` and `auth` creators
  - a. Update db.config.server.ts
  - b. Update auth.server.ts
  - c. Adjust all code using `db` and `auth`
7. drizzle.config.ts and .env
8. Run first migration
9. Deploy to Cloudflare

## 1. Create empty Cloudflare-based React Router project
```
npm create cloudflare@latest -- project-name --framework=react-router
cd project-name
npm install
```

## 2. Login to Cloudflare via wrangler
```
npx wrangler login
```

## 3. Create D1 database via wrangler
```
npx wrangler d1 create urlShortenerDb
```
Choose the option to write the resulting configuration to `wrangler.jsonc`.

Example:
```json
"d1_databases": [
		{
			"binding": "urlShortenerDb",
			"database_name": "urlShortenerDb",
			"database_id": "012345-abcdef",
			"migrations_dir": "migrations",
		}
```

## 4. Copy files to new project folder

- app/
- drizzle.config.ts
- update package.json
  - dependencies: drizzle-orm, better-auth
  - devDependencies: drizzle-kit
  - copy drizzle-related scripts (starting with "db:")

Run `npm install`.

## 5. Generate Cloudflare & React Router types
```
npm run typecheck
```

## 6. Pass `env` parameter to `db` and `auth` creators

### 6a. Update db.config.server.ts
Change db.config.server to this:
```ts
import { drizzle } from "drizzle-orm/d1";
import * as schema from "./schemas/urls.schema.server";

export const getDb = (env: Env) => {
  return drizzle(env.urlShortenerDb, { schema });
}
```

### 6b. Update auth.server.ts
Replace this code
```ts
export const auth = betterAuth({
...
})
```
with this
```ts
export const getAuth = (env: Env) => {
  const db = getDb(env);
  return betterAuth({
  ...
  })
};
```

### 6c. Adjust all code using `db` and `auth`

- Pass `context.cloudflare.env` from a route's `loader` and `action` down to all methods using `db` and `auth`.
- `context` is another property of `loader` and `action` argument object.

Example:
```ts
export const loader = async ({ request, context }: Route.LoaderArgs) => {
  await requireUserAuthenticated(context.cloudflare.env, request);
  //...
  const urls = await getUrls(context.cloudflare.env);
```

## 7. drizzle.config.ts and .env

Change drizzle.config.ts to this:
```ts
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  schema: "./app/services/schemas",
  out: './migrations',
  dialect: 'sqlite',
  driver: 'd1-http',
  dbCredentials: {
    accountId: process.env.CLOUDFLARE_ACCOUNT_ID!,
    databaseId: process.env.CLOUDFLARE_DATABASE_ID!,
    token: process.env.CLOUDFLARE_D1_TOKEN!,
  },
});
```

Create `.env` file with these values:
```.env
CLOUDFLARE_ACCOUNT_ID=
CLOUDFLARE_DATABASE_ID=
CLOUDFLARE_D1_TOKEN=
```

Retrieve the values from Cloudflare Dashboard:
- CLOUDFLARE_ACCOUNT_ID: Account home > 3 dot menu > Copy Account ID
- CLOUDFLARE_DATABASE_ID: database UUID - in Storage & Databases > D1 SQL database
- CLOUDFLARE_D1_TOKEN: [Create token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with D1 Edit permissions

## 8. Run first migration
```
npm run db:generate
npm run db:migrate
```

## 9. Deploy to Cloudflare
```
npm run deploy
```
