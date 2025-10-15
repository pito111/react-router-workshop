# Lab 3 hints

You can use hidden input for the delete functionality

```tsx
<fetcher.Form method="delete">
  <button type="submit">Delete</button>
  <input
    type="hidden"
    name="short-url"
    value={url.shortUrl}
  ></input>
</fetcher.Form>
```
