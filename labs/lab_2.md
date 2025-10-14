# Lab 2: Data fetching

## Tasks

1. List URLs
  - create `app/services/` folder with `db.server.ts` file and mock `getUrls` function with hardcoded array of url objects.
  - Implement data loading via `loader(...)` in `/dashboard` route
  - Show list of URLs in `/dashboard` route UI component
2. Redirection of short URL
  - implement mocked function `getUrl` that returns one url object
  - Add a wildcard route (`"*"`) to implement redirection of short urls.
  - Add `ErrorBoundary` if redirection unsuccessful (e.g. 404 Not found)

URL object example:
```js
{
  shortUrl: "rr",
  url: "https://reactrouter.com",
}
```

[Hints](hints/lab_2_hints.md)
