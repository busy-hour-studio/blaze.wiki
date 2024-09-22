<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="#started">Getting Started</a>
- <a href="#enabling">How To Convert Action/REST API to TRPC Automatically?</a>
- <a href="type-safe">How To Get a Type-Safety TRPC?</a>

<h2 id="started">Getting Started</h2>

Starting from version 4.0.0 and above, `Blaze` allow any actions to be converted into a TRPC procedure automatically. To start using `trpc` in your `Blaze` server, you need to install `@trpc/server` (`npm i @trpc/server`) to allow the conversions to works.

<h2 id="enabling">How To Convert Action/REST API to TRPC Automatically?</h2>

To convert your services actions into a TRPC procedure, you can start by adding the `trpc` properties into your actions and defined it as a `mutation` or a `query`.

```ts
import { z, BlazeCreator } from '@busy-hour/blaze';

const createUserValidator = BlazeCreator.action.validator({
  body: z.object({
     // your validation in here
  }),
});

const createUser = BlazeCreator.action({
  rest: 'POST /',
  validator: createUserValidator,
  trpc: 'mutation', // Defining these actions as a mutation
  async handler(ctx) {
    // Do something about user request
  }
});

export default createUser;

```

<h2 id="type-safe">How To Get a Type-Safety TRPC?</h2>

To allow a full Type-Safety support on the TRPC actions/procedures, please install `@busy-hour/blaze-types` with at least version 0.2.0 (`npm install @busy-hour/blaze-types@latest`) and please refer on how to use it on our [examples](https://github.com/Busy-Hour-Studio/blaze/blob/4.x.x-rc/example/index.ts).