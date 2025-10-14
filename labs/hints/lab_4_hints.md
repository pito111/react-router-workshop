# Lab 4 hints

```ts
import { db } from "./db.config.server";
import { urls } from "./schemas/urls.schema.server";
import { eq } from "drizzle-orm";

export const getUrls = async () => {
  return db.select().from(urls).all();
};

export const getUrl = async (shortUrl: string) => {
  return db.select().from(urls).where(eq(urls.shortUrl, shortUrl)).get();
};

export const createUrl = async (shortUrl: string, url: string) => {
  await db.insert(urls).values({ shortUrl, url }).run();
};

export const deleteUrl = async (shortUrl: string) => {
  await db.delete(urls).where(eq(urls.shortUrl, shortUrl)).run();
};
```
