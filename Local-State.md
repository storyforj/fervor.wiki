Fervor uses [Redux](http://redux.js.org/) to handle local state. The Fervor way is to try to minimize needing to think about state management. The Form helper and routing systems mixed with some auth helpers should account for many cases. Local React state is also usually the right choice. Sometimes, however, it is useful to have state that is tracked at the top level of your app and shared either across pages or components. 

Here's how you could hook into Redux for this purpose:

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

> Note - right now, it is not possible to add a new reducer, it'd be really easy to add this functionality though. I just haven't needed it yet.