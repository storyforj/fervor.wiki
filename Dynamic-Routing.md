# Dynamic Routing

Sometimes, you'd like routes and code splits to be unrelated. In this doc I'll explain how a single code split can have multiple endpoints associated with it. This is useful for a mode "single page app" type application. Under the hood fervor accommodates for this behavior by using react-router's "render" prop in addition to caching modules that are loaded to provide for a seamless experience.

Let's start from the route. In your URLs js file you should do something like this:

```
import Loading from './apps/Loading';
import E404 from './apps/FourOhFour';
import E500 from './apps/FiveHundred';

export default {
  loading: Loading,
  e404: E404,
  e500: E500,

  '/blog/:id/edit': {
    loader: () => import('./apps/BlogEdit'),
    exact: false,
  },
};
```

By default we set "exact" to true for all URLs specified in urls.js. This is the opposite of the default for react router, but we think for this file and our use cases it is generally the default we want. Setting `exact: false` basically allows for "single page app mode".

Next - what you should do is add some routes/switches

```
import { React, PropTypes, Route, Switch, compose, connect } from 'fervor/lib';

import HTMLEditor from './HTMLEditor';
import MetaEditor from './MetaEditor';

class BlogEditor extends React.PureComponent {
  render() {
    return (
      <React.Fragment>
        <Switch location={this.props.location}>
          <Route path="/blog/:id/edit/html" render={(props) => <HTMLEditor {...props} />} />
          <Route path="/blog/:id/edit/meta" render={(props) => <MetaEditor {...props} />} />
        </Switch>
        <Route path="/blog/:id/edit" render={(props) => <div>test</div> } />
      </React.Fragment>
    );
  }
}

BlogEditor.defaultProps = {};
BlogEditor.propTypes = {
  location: PropTypes.object.isRequired,
};

export default compose(
  connect(
    (state) => ({
      location: state.router.location,
    }),
  ),
)(BlogEditor));
```

By configuring things like the above, you will make sure the routing always responds, and you have full control over what is rendered rather that allowing react-router to make guesses. For instance, the way we feed location directly into the switch and the way we pass props down into Route render methods makes sure a) unneeded renders don't occur and b) makes sure things do get rendered when they should.

And that's it really - you could further nest routes infinitely. They will continue to respond as you'd expect. As always, this is fully compatible across both client and server side.