After you create your first app one of the files you'll see is called `urls.js`. This is the central hub of your app. Here's an example file routing file:

```
import Loading from './apps/Loading';
import E404 from './apps/E404';
import E500 from './apps/E500';

export default {
  'loading': Loading,
  'e404': E404,
  'e500': E500,

  '/': () => import('./apps/Home'),

  '/login':() => import('./apps/Auth/Login'),
  '/register': () => import('./apps/Auth/Register'),

  '/post/create': () => import('./apps/Posts/View'),
  '/post/:id': () => import('./apps/Posts/Create'),
  '/users/:id/posts': () => import('./apps/Posts/UserPosts'),
  '/users/:id/posts/:tags': () => import('./apps/Posts/UserPosts'),
};

```

When you visit any of these paths from a browser, the server will deliver the HTML described by the component specified. Once the page starts loading, the user will see the HTML loaded, and the corresponding JavaScript is loaded asynchronously shortly after (with no visible disruption to the user). 

> Important - Fervor employs a feature known as "Code Splitting". In order to take advantage you should define your routes like so `() => import('./apps/xyz')`. It is recommended that you only include files from your "apps" or "components" folder. You can use the same dynamic import functionality anywhere in your application.

Loading and error page components can also be defined here. If they are not defined a default will be provided by Fervor. They are bundled with the base of the app, so that they are easily available at all times.

### Links

It is important to mention that to link from one page to another you should use the 'Link' component. This takes advantage of client side routing (if JS is enabled for this users's browser). This component also falls back to server-side routing when JS is off. 

Here's an example:

```
import { Link, React } from 'fervor/lib';

export default () => (
  <div>
    <Link to='/login'>Login</Link>
    <Link to='/register'>Register</Link>
  </div>
);
```

After a user clicks on a Link, Fervor will lazy load the bundle of JS required, then make any GraphQL requests required to load the page. This should result in the quickest possible load time for the next page. If a user clicks on a Link that they've previously loaded, the JS will be pre-cached and the only thing requested will be the GraphQL.

### URL Params

Sometimes your apps will need parameters from your URL. These params are always passed in as parameters to your App component. You can access these parameters by accessing `props.match` from an App component. You could also use this `match` prop when you use graphql. Here's a full example:

```
// urls.js
export default {
  '/post/:postId': () => import('./apps/Posts/View'),
}
```

```
// apps/Posts/View
import { React, PropTypes, graphql, compose, Link } from 'fervor/lib';

const getPost = gql`
  query PostById($id: Int!) {
    groupById(id: $id) {
      title
      body
    }
  }
`;

const Post = ({ match, data }) => (
  <div>
    <header>
      <Link to={`/posts/${match.params.postId}`}>{data.title}</Link>
    </header>
    <article>{data.body}</article>
  </div>
);

export default compose(graphql(getPost, {
  options: ({ match: { params } }) => ({
    variables: {
      id: params.postId,
    },
  }),
}))(Group);
```

### Manual Redirection

In order to redirect a user manually you'll want to take advantage of our historyActions. Here's a quick example:

```
import { React, historyActions, connect} from 'fervor/lib';

const GotoExample = () => (
  <Button onClick={() => props.pushHistory('/') }>Go Home</Button>
);

export default connect(
  (state) => ({
    location: state.router.location,
  }),
  (dispatch) => ({
    pushHistory: (pathname) => dispatch(historyActions.push(pathname)),
  }),
)(GotoExample);
```

What we're doing here is hooking the "push" historyAction into the app component using "connect". connect is used to update the internal state of the app. There are many components and tools that do this automatically under the hood like "Link" and "Form". Also, many of the graphql connection mechanisms automatically do this as well. More on this later!