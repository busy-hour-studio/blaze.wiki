<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="#started">Getting Started</a>
- <a href="#create">How To Validate Action/REST API Call Automatically?</a>
- <a href="#openapi">How To Create OpenAPI Spec Of The REST API?</a>

<h2 id="started">Getting Started</h2>

`Blaze` by design support auto validation on every action call/REST API call. From version `3.0.0`, you need to install `@asteasolutions/zod-to-openapi` (`npm i @asteasolutions/zod-to-openapi`) to make the auto doc OpenAPI Spec works.

<h2 id="create">How To Validate Action/REST API Call Automatically?</h2>

To create validator for your Action/REST API Call, you can create by using `BlazeCreator.action.validator`/`BlazeCreator.event.validator` functions or use the `satisfies ActionValidator` keyword.

```ts
import { z, Action, ActionValidator } from '@busy-hour/blaze';

const createUserValidator = {
  body: z.object({
     // your validation in here
  }),
} satisfies ActionValidator;

const createUser = {
  rest: 'POST /',
  validator: createUserValidator,
  async handler(ctx) {
    // Do something about user request
  }
} satisfies Action;

export default createUser;

```

<h2 id="openapi">How To Create OpenAPI Spec Of The REST API?</h2>

To create an OpenAPI Spec for your REST API, you can create the `openapi` spec information by using `BlazeCreator.action.openapi` function or `satisfies ActionOpenAPI` keyword.

```ts
import { z, Action, ActionOpenAPI, ActionValidator } from '@busy-hour/blaze';

const userOpenApi = {
  body: {
    type: 'application/json',
    description: 'Create a new user',
    required: true,
  },
  responses: {
    200: {
      description: 'User created',
    },
    400: {
      description: 'Bad Request',
    },
  },
} satisfies ActionOpenAPI;

const createUserValidator = {
  body: z.object({
     // your validation in here
  }),
} satisfies ActionValidator;

const createUser = {
  rest: 'POST /',
  openapi: userOpenApi,
  validator: createUserValidator,
  async handler(ctx) {
    // Do something about user request
  }
} satisfies Action;

export default createUser;
```