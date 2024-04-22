<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="#what">What Is Action?</a>
- <a href="#create">How To Create An Action?</a>
- <a href="#before">How To Add Validation Before Action?</a>
- <a href="#after">How To Modified The Response After Action?</a>

<h2 id="what">What Is Action?</h2>

Action is an `action` need to be exectued that can happen when a user do a `REST API` call or when there is a communication between services. An action in Blaze can be used internally only through `BlazeContext` or can be used internally and externally through `BlazeEvent` and `REST API`.

<h2 id="create">How To Create An Action?</h2>


To create your own action, you can start by adding a function to the `actions` property of your service definition or you can create an `action` outside of the service definition.

```ts title="user.ts"
import type { Service } from "@busy-hour/blaze";


const service: Service = {
  actions: {
    // Create user Action
    create(ctx) {
      REST: 'POST /',
      async handler(ctx) {
        // Do something about user request
      }
    }
  },
  events: {
    // ...
  },
};

export default service;
```

```ts
// user.create.ts

import type { Action } from "@busy-hour/blaze";

const createUser: Action = {
  rest: 'POST /',
  async handler(ctx) {
    // Do something about user request
  }
}

export default createUser;

// user.ts
import type { Service } from "@busy-hour/blaze";
import createUser from './user.create'

const service = {
  actions: {
    // Create user Action
    create: createUser
  },
  events: {
    // ...
  },
} as const satisfies Service; // use as const here for type safety context call/emit/event reason

export default service;
```

<h2 id="before">How To Add Validation Before Action?</h2>

In Blaze Action, there is a property named as `hooks` that could contain two types of hooks, `before` and `after` hooks. To make a validation in a Blaze, we recommend doing it inside the after hooks since our design principle are that the `handler` inside `action` basically the main functions of an `action`. Therefore, we recommend doing a validation inside an `before hooks`.

To create your own `before hooks`, you can start by adding an `before` function in the `hooks` property of your action.

```ts title='create.user.ts'
import type { Action } from "@busy-hour/blaze";

const createUser = {
  rest: 'POST /',
  hooks: {
    before(ctx) {
      // Do some validation
    }
  },
  async handler(ctx) {
    // Do something about user request
  }
} satisfies Action;

export default createUser;
```

If you need to do multiple validations that need to be done one after the other, you can add an array of `before hooks`.

```ts title='create.user.ts'
// validation.user.ts

import type { BeforeHookHandler } from '@busy-hour/blaze';

export const validateUserEmail = (ctx) => {
  // Do some validation on the user email
} satisfies BeforeHookHandler;

export const validateUserPassword = (ctx) => {
  // Do some validation on the user password
} satisfies BeforeHookHandler;

// create.user.ts
import type { Action } from "@busy-hour/blaze";
import { validateUserEmail, validateUserPassword } from './validation.user';

const createUser = {
  rest: 'POST /',
  hooks: {
    before: [validateUserEmail, validateUserPassword],
  },
  async handler(ctx) {
    // Do something about user request
  }
} satisfies Action;

export default createUser;
```

<h2 id="after">How To Modified The Response After Action?</h2>

In Blaze Action, there is a property named as `hooks` that could contain two types of hooks, `before` and `after` hooks. To modified the response after an action is executed, we recommend doing it inside the `after` hooks. Just like the `before hooks`, `after hooks` can accept a function or an array of functions.

```ts title='create.user.ts'
import type { Action } from "@busy-hour/blaze";

const createUser = {
  rest: 'POST /',
  hooks: {
    after(ctx) {
      // Do some validation
    }
  },
  async handler(ctx, resp) {
    // Do something about user request

    // return the modified response or return a new data instead
    return resp;
  }
} satisfies Action;

export default createUser;
```

Keep in mind that an `after hooks` expect you to return a data, it can be the exact same data (using the `resp` from the params`) or totally different new data.