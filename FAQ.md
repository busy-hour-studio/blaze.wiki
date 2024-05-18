<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="#how-to-start">How To Start My Backend Server?</a>
- <a href="#how-to-cors">How To Disable CORS?</a>
- <a href="#how-to-call">How To Make a Call Between Action/Event?</a>
- <a href="#how-to-diff">How To Differentiate a Call Is a REST or Not?</a>
- <a href="#how-to-set">How To Set Request Body, Params, and Header In a Call or Event?</a>
- <a href="#why-params-body">Why There Is Body and Params In The Context?</a>

<h2 id="how-to-start">How To Start My Backend Server?</h2>

To start your backend server, you can read more the detail in our [Getting Started#How To Start My Backend Sever](https://github.com/Busy-Hour-Studio/blaze/wiki/Getting-Started#start).

<h2 id="how-to-cors">How To Disable CORS?</h2>

By design, `Blaze` are runs on top of `Hono` which means `hono/cors` and any other `hono` middlewares can be used on `Blaze`.

```ts
import { Blaze } from '@busy-hour/blaze'
import { cors } from 'hono/cors'

const app = new Blaze({})

app.router.use(cors())

```

In Blaze version 3.2.x, we already expose some of the `hono` middleware and helper so you can import it directly from `blaze` and use it on the service `middlewares` properties.

- CORS

```ts
import { Blaze } from '@busy-hour/blaze'
import { cors } from '@busy-hour/cors'

const app = new Blaze({
  middlewares: [['ALL', cors()]],
  path: ...,
})

```

- Body Limit

```ts
import { Blaze } from '@busy-hour/blaze'
import { bodyLimit } from '@busy-hour/body-limit'

const app = new Blaze({
  middlewares: [['ALL', bodyLimit({ size: 100 * 1024 })]],
  path: ...,
})

```

<h2 id="how-to-call">How To Make a Call Between Action/Event?</h2>

To make a call between action/events, you can use the `call` functions to call an action or the `event` functions that to call an event that the `BlazeContext` provide.

```ts

async handler(ctx) {
  const [resp] = await ctx.call('rooms.get', { id: 1 })

  // Do something about the response
}

```

<h2 id="how-to-diff">How To Differentiate a Call Is a REST or Not?</h2>

To differentiate a Context call or a REST, you can use the `isRest` property that `BlazeContext` provide.

```ts

async handler(ctx) {
  if (ctx.isRest) {
     // Do something if it a REST API call
  }
}

```

<h2 id="how-to-set">How To Set Request Body, Params, and Header In a Call or Event?</h2>

To set a request body, params, and header into the `BlazeContext` call or event, you just need to pass the body, params, and header with the specific order in the call/event functions.

```ts

ctx.call('ACTION_NAME', REQUEST_BODY, REQUEST_PARAMS, REQUEST_HEADER)
ctx.event('ACTION_NAME', REQUEST_BODY, REQUEST_PARAMS, REQUEST_HEADER)

```

<h2 id="why-params-body">Why There Is Body and Params In The Context?</h2>

By default, the user payload (`JSON`) is being merged with user request parameters. Since there might be a use case where the user not sending a `JSON` payload then we cannot merge the `request.body` and the `request.params`, therefore we need some sort of way to access both the data even if the user payload is not a `JSON`.

If you are sure that the user request will always be a `JSON`, then we recommend using `ctx.params` but if the user payload can be something that is not a `JSON`, we recommend using `ctx.request.body`.

Keep in mind that, if the user payload is not a `JSON` we recommend you to always pass the request parameter (e.g. `ctx.request.params`) in the third argument of `ctx.call` or `ctx.event` ([more details](#how-to-set)).