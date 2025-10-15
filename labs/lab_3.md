# Lab 3: Forms

## Tasks

- Add a nested form route `/dashboard/new-url`
- Create the form UI:
  - Create "Add new URL" link / button on the dashboard
  - The form should appear after clicking on the link / button and route should change to `/dashboard/new-url`
  - The form should appear on the top, with existing URLs below
  - The form should contain a Submit and a Cancel button, both hiding the form, showing the original Dashboard with a list of URLs.
- Create a mock `createUrl(...)` method to save the record.
- Implement form submission and save data via `action(...)` method.
- Implement delete functionality. Add delete button next to each URL item. Use [fetcher API](https://remix.run/docs/en/main/hooks/use-fetcher).

## Go to [Hints](hints/lab_3_hints.md)
