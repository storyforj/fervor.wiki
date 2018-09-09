Fervor uses [Apollo Link State](https://www.apollographql.com/docs/link/links/state.html) to handle client state. The Fervor way is to try to minimize needing to think about state management. The Form helper and routing systems mixed with some auth helpers should account for many cases. Local React state is also usually a good approach (don't over think things!). Sometimes, however, for much larger client applications (think drag and drop interfaces and lots of complex interactions) client state is really useful. It clarifies your codes logic, and separate concerns.

Here's an example of simple "Counter" app using apollo link state:

```
// src/graph/client.js
import counter from './client/counter';
import other from './client/other';

export default [counter, other];

// src/client/counter
import { gql } from 'graphql-tag';

export default {
  typeDefs: `
    type Counter {
      value: Int!
    }
    type Mutation {
      incrementCounter(): Counter
    }
    type Query {
      counter: Counter
    }
  `,
  defaults: {
    counter: {
      value: 0,
      __typename: 'Counter',
    },
  },
  resolvers: {
    Mutation: {
      incrementCounter: (_, _2, { cache }) => {
        const query = gql`
          query { counter @client {
            value
          }}
        `;

        const previous = cache.readQuery({ query });
        const counter = { value: previous.counter.value + 1, __typename: 'Counter' };
        const data = { counter };

        // you can also do cache.writeData({ data }) here if you prefer
        cache.writeQuery({ query, data });
        return counter;
      },
    },
  },
};

// src/apps/Counter.js
import React from 'react';
import gql from 'graphql-tag';
import { Query, Mutation } from 'react-apollo';

const counterQuery = gql`
query {
  counter @client {
    value
  }
}
`;

const counterMutation = gql`
mutation IncrementCounter {
  incrementCounter @client {
    counter @client {
      value
    }
  }
}`;

export default () => (
  <Query query={counterQuery}>
    {({ data }) => (
      <React.Fragment>
        <Mutation mutation={counterMutation}>
          {(mutate) => (
            <React.Fragment>
              <span className="counter-text">{data.counter.value}</span>
              <button className="counter-button" onClick={mutate}>Counter</button>
            </React.Fragment>
          )}
        </Mutation>
      </React.Fragment>
    )}
  </Query>
);

```

> These docs are pretty basic right now. Open issues, ask us questions. Join our gitter community. This is a pretty new feature!

## Why Apollo Link State

A big, problem when you have client state and server db state is that the source of truth goes missing. In addition, the merging of data is repetitive and painful. We went with Apollo link state because not needing to manage 2 data separate sources "graphql and redux" concurrently is really useful. In addition, the `@client` directives make it really clear where the data is coming from and where it is going. 

> There are other reasons - find me (@parris) in SF - let's grab some beers and I'll tell you some horror stories

## A little bit of Redux (for now)

Currently (temporarily), we also use Redux in a single spot when it comes to redirecting users from one page to another:

```
import { React, historyActions, compose, connect } from 'fervor/lib';

const ExampleComponent = () => (...);

// compose comes from apollo
export default compose(
  // comes from react-redux
  connect(
    (state) => ({ location: state.router.location }),
    (dispatch) => ({ pushHistory: (pathname) => dispatch(historyActions.push(pathname)), }),
  ),
  // graphql comes from apollo
  graphql(someQuery, { ... })
)(ExampleComponent);
```

> Note - we have a goal of moving routing logic into an apollo-link-state resolver