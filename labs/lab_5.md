# Lab 5 Authentication

## Install [Better Auth](https://better-auth.com)

```
npm install better-auth
```

## Configure Better Auth

- Add `auth.server.ts` file to `app/services` with this content:

```ts
import { betterAuth } from "better-auth"
import { drizzleAdapter } from "better-auth/adapters/drizzle";
import { db } from "./db.config.server";
import { redirect } from "react-router";

export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "sqlite",
  }),
  emailAndPassword: {
    enabled: true,
  },
});
```

## Generate Drizzle schema for Better Auth tables

Go to `app/services` folder and run
```
npx @better-auth/cli@latest generate --config auth.server.ts --output schemas/auth-schema.server.ts
```

The generated schema should now be imported to `auth.server.ts` and added to `betterAuth` config:

```ts
//...
import * as authSchema from "./schemas/auth-schema.server";
//...
export const auth = betterAuth({
  database: drizzleAdapter(db, {
    provider: "sqlite",
    schema: {
      ...authSchema,
    }
//...
```

## Update db.config.server.ts with the auth schema

```ts
//...
import * as schema from "./schemas/urls.schema.server";
import * as authSchema from "./schemas/auth-schema.server";
//...
export const db = drizzle(client, { schema: { ...schema, ...authSchema } });
```

## Run migration
```
npm run db:generate
npm run db:migrate
```

## API endpoint

Create `/api/auth` route matching `app/routes/api/auth.ts` file containing:

```ts
import type { ActionFunctionArgs, LoaderFunctionArgs } from "react-router"

import { auth } from "~/services/auth.server"

export async function loader({ request }: LoaderFunctionArgs) {
    return auth.handler(request)
}
export async function action({ request }: ActionFunctionArgs) {
    return auth.handler(request)
}
```

## Add client-side library
Inside `app/lib` create a file `auth-client.ts` containing:
```ts
import { createAuthClient } from "better-auth/react";

export const authClient = createAuthClient({
  fetchOptions: {
    onError: (ctx) => {
      alert(ctx.error.message)
      console.error(ctx.error)
    },
  }
});
```

## Sign-in page
Create a auth/signin route matching `routes/auth/signin.tsx` file containing:

```tsx
import { useState } from "react"
import { Form } from "react-router"
import { authClient } from "~/lib/auth-client"

export default function SignIn() {
  const [email, setEmail] = useState("")
  const [password, setPassword] = useState("")

  const signIn = async (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault()
    await authClient.signIn.email({ email, password, callbackURL: "/dashboard"})
  }

  return (
    <div className="m-4 sm:w-1/2 sm:mx-auto md:w-1/3 lg:w-1/4 p-4 rounded border border-gray-400">
      <h2 className="mb-4 text-lg">
        Sign In
      </h2>
      <Form onSubmit={signIn} className="flex flex-col">
        <input
          type="email"
          name="email"
          value={email}
          placeholder="E-mail"
          onChange={(e) => setEmail(e.target.value)}
          className="m-4 py-2 px-3 rounded border border-gray-300"
        />
        <input
          type="password"
          name="password"
          value={password}
          placeholder="Password"
          onChange={(e) => setPassword(e.target.value)}
          className="m-4 py-2 px-3 rounded border border-gray-300"
        />
        <button type="submit">Sign In</button>
      </Form>
    </div>
  )
}
```

## Sign-up page
Create a auth/signup route matching `routes/auth/signup.tsx` file containing:

```tsx
import { useState } from "react"
import { Form } from "react-router"
import { authClient } from "~/lib/auth-client"

export default function SignUp() {
  const [email, setEmail] = useState("")
  const [name, setName] = useState("")
  const [password, setPassword] = useState("")

  const signUp = async (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault()
    await authClient.signUp.email({ email, password, name, callbackURL: "/dashboard" })
  }

  return (
    <div className="m-4 sm:w-1/2 sm:mx-auto md:w-1/3 lg:w-1/4 p-4 rounded border border-gray-400">
      <h2 className="mb-4 text-lg">
        Sign Up
      </h2>
      <Form onSubmit={signUp} className="flex flex-col">
        <input
          type="text"
          name="name"
          value={name}
          onChange={(e) => setName(e.target.value)}
          placeholder="Name"
          className="m-4 py-2 px-3 rounded border border-gray-300"
        />
        <input
          type="email"
          name="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="Email"
          className="m-4 py-2 px-3 rounded border border-gray-300"
        />
        <input
          type="password"
          name="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Password"
          className="m-4 py-2 px-3 rounded border border-gray-300"
        />
        <button
          type="submit"
          className="m-4 py-2 px-3 hover:bg-gray-50 rounded border border-gray-400 font-medium cursor-pointer"
        >
          Sign Up
        </button>
      </Form>
    </div>
  )
}
```

## Tasks
- Use `auth.api.getSession()` method to create a function that checks if user is logged in
  - it throws `redirect('/auth/signin)` in negative case
- Add `userId` column to `urls` table which is a foregn key to `user` table's `id` column
  - don't forget to run migration
- Display URL author's name on the dashboard
  - Hint: use [leftJoin](https://orm.drizzle.team/docs/joins)
- Create a sign-out link
