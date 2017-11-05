In order to both get all the latest and greatest features and make coding quick/easy Fervor requires some amount of predictability. By supplying a routing system and predictable Forms we can render and process code server side and client-side. By supplying, migrations, PostgraphQL and auth features we can more easily server side render and we can more easily allow developers to just get up and running quickly. While we have made many of these decisions almost all of them are reversible. We very much like the "batteries included but replaceable" philosophy. At the end of this guide we'll describe how you could override almost any of our built in configurations.

* [Routing](#routing)
* [Components](#components)
* [Forms](#forms)
* [Styling](#styling)
* [Migrations](#migrations)
* [Auth](#auth)
* [GraphQL Overrides](#graphql-overrides)
* [Custom Middleware](#custom-middleware)
* [Custom Configuration](#custom-configuration)
* [Progressive Web Apps](#progressive-web-apps)

## Routing

After you create your first app one of the files you'll see is called `urls.js`. This is the central hub of your app. Here's an example file routing file:

```
import Home from './apps/Home';
import Login from './apps/Auth/Login';
import Register from './apps/Auth/Register';
import ViewPost from './apps/Posts/View';
import CreatePost from './apps/Posts/Create';
import UserPosts from './apps/Posts/UserPosts';

export default {
  '/': Home,

  '/login': Login,
  '/register': Register,

  '/post/create': ViewPost,
  '/post/:id': CreatePost,
  '/users/:id/posts': UserPosts,
  '/users/:id/posts/:tags': UserPosts,
};

```

When you visit any of these paths from a browser, the server will deliver the HTML described by the component specified. Once the page starts loading, the user will completely see the HTML loaded, and the corresponding JavaScript is loaded asynchronously shortly after (with no visible disruption to the user). 

> Important - Fervor employs a feature known as "Code Splitting". In order to achieve this all imports listed in `urls.js` this file will be loaded lazily. It is recommended that you only include files from your "apps" or "components" folder.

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
import PostView from './apps/Posts/View';

export default {
  '/post/:postId': PostView,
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
)(Login);
```

What we're doing here is hooking the "push" historyAction into the app component using "connect". connect is used to update the internal state of the app. There are many components and tools that do this automatically under the hood like "Link" and "Form". Also, many of the graphql connection mechanisms automatically do this as well. More on this later!

## Apps/Components

2 of the folders included when you use `fervor create` are apps and components. Both of these folders store React components. Components is used as a place to define shared components (across your apps), and Apps is used to house your Apps specific code. The Fervor way is to store any components that you think will be "uncommon" in the apps folder.

Fervor also includes a few helper components that you should take advantage of.

### Document

The document component, helps you change the title of the page. Here's an example:

```
import { Document, React, PropTypes } from 'fervor/lib';

const Template = ({ children, title }) => (
  <Document title={title}>
    { children }
  </Document>
```

The above shows off a common component called "Template". Template is the kind of component you'd store in the `components` folder. Our Template component, uses "Document" to change the title. We often would wrap this around all the code in our apps.

## Forms

## Styling

## Migrations

## Auth

## GraphQL Overrides

## Custom Middleware

## Custom Configuration

## Progressive Web Apps
