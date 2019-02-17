# Backend Development Workflows

After struggling with trying to get boot times for the dev server down. We decided to tackle this problem another way. This article will describe a variety of methods to test your backend code quickly.

## Hot Reloading

Many of the code paths in Fervor are hot reloadable with a just a tiny bit of work. The strategy here is to do a dynamic require in development while preloading the module for improved boot times in production. Within all fervor dev server scripts we clear out the require cache which allows the dynamic require to work. Do not use this strategy for any client code (it should be hot reloaded using various strategies).

### Hot Reloadable Middleware

Here's an example `middleware/index.js` file

```
import KoaRouter from 'koa-router';

import './cacheControl';
import './health';

export default async ({ app, options }) => {
  app.use((...args) => require('./cacheControl').default(...args));

  const router = new KoaRouter();
  router.get('/health', (...args) => require('./health').default(...args));

  app.use(router.routes());
};
```

```
// ./health.js
export default async (ctx) => {
  ctx.response.type = 'application/json';
  ctx.body = { status: '200 OK' };
};
```

The above examples shows 2 different types of middleware. One that is applied before every request and the other is only applicable for the `/health` endpoint. In both cases, the middleware is actually the anonymous function `(...args) => ` that requires some specific module on every request. What this does is allow you to update it in dev. In production, the require cache will kick in so it shouldn't cause any slow downs (this is also why we import at the beginning of the file).

### Hot Reloadable GQL Resolvers

The only part that is hot reloadable for graphql is the resolver. Your typedefs unfortunately can't be hot reloaded (more on this in the next section). That being said, the resolver is the thing that changes the most often. Here's an example plugin that allows it's resolver to be hot reloadable

```
import { makeExtendSchemaPlugin, gql } from 'graphile-utils';

import './resolver';

export default [makeExtendSchemaPlugin(
  () => ({
    typeDefs: gql`
      type HealthPayload {
        ok: Boolean!
      }
      extend type Query {
        health: HealthPayload
      }
    `,
    resolvers: {
      Query: {
        health: (...args) => require('./resolver').default(...args), // eslint-disable-line global-require
      },
    },
  }),
)];
```

Much like the previous middleware example there is a dynamic require that loads the actual resolver.

Just for completeness here's that resolver file:

```
export default async () => {
  return { ok: true };
};
```

## Backend Only Dev Server

Hot reloading is great and all, but you may prefer to just run your code without all that pesky client code slowing things down. The slowest part of the starting up the server is webpack, that being said you can run everything except webpack using this command `fervor startDevBackendOnly` or `fervor-debug startDevBackendOnly` which will run the backed server with the inspector turned on.

Useful for:

- Rapidly changing/updating gql configuration, types
- Rapidly iterating on middleware configuration
- Testing JS being turned off scenarios (client code will still produce HTML + CSS)

## TDD

All of the above practices actually support TDD By splitting code up like this, you can more easily unit test the portions of code that really should be unit tested. Moreover, you won't need to run a server to test that code. For instance the test for our health check middleware would be:

```
import './health';

describe('health', () => {
  it('delivers an OK response', () => {
    const ctx = { response: {} };
    health(ctx);

    expect(ctx.response.type).toBe('application/json');
    expect(ctx.body.status).toBe('200 OK');
  });
});
```

You're not worrying about how koa accepts/delivers responses. Or worrying how your middleware plugs in to it. You get a 2 for 1 deal here. Hot reloading becomes possible and TDD becomes simple.