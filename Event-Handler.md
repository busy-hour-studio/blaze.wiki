<h1 align='center'>🔥 Blaze</h1>
<div align='center'>
An event driven framework for 🔥 Hono.js
</div>

<h2 id="table">Table of Contents</h2>

- <a href="#what">What Is Event?</a>
- <a href="#create">How To Create An Event?</a>

<h2 id="what">What Is Event?</h2>

Event is a `function` that can be run whenever an `action` is running or when another `event` is triggered. Event are meant to be a "fire and forget" type of event and do not return any value.

<h2 id="create">How To Create An Event?</h2>

To create your own event, you can start by adding a function to the `events` property of your service definition or you can create an `event` outside of the service definition.

```ts
// user.log.event.ts

import { BlazeCreator } from "@busy-hour/blaze";

const logUserCreation = BlazeCreator.event({
  async handler(ctx) {
    // Do something about user request
  }
});

export default logUserCreation;

// user.ts
import { BlazeCreator } from "@busy-hour/blaze";
import logUserCreation from './user.log.event'

const service = BlazeCreator.service({
  actions: {
    // ...
  },
  events: {
    logUserCreation
  },
});

export default service;
```