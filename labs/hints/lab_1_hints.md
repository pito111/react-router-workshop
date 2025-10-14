# Lab 1 hints

### [Create a react router project](https://reactrouter.com/start/framework/installation):

Use official react-router template to create a new project
```
npx create-react-router@latest my-react-router-app
```

Change directory to the project folder
```
cd my-react-router-app
```

Install dependencies
```
npm install
```

Run the app in development mode
```
npm run dev
```

### Adding a new route

`routes.ts` file:

```ts
import { type RouteConfig, index, prefix, route } from "@react-router/dev/routes";

export default [
  index("routes/home.tsx"),
  route("dashboard", "routes/dashboard.tsx"),
] satisfies RouteConfig;
```

`dashboard.tsx` file in routes folder:

```tsx
export default function Dashboard() {
  return (
    <main>
      <div>
        <h1>Dashboard</h1>
      </div>
      <div>Hello world!</div>
    </main>
  );
}
```
