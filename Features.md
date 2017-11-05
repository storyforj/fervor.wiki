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

Forms in Fervor serve as a shortcut for common operations. Here's an example of one:

```
import { React, PropTypes, Form, gql, graphql, compose } from 'fervor/lib';

const createPost = gql`
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    post {
      id
      name
      personId
    }
  }
}`;

const getCurrentUser = gql`
query {
  currentPerson {
    id
    role
  }
}`;

const NewPost = ({ data }) => (
  <Form mutation={createPost} redirectTo="/group/${createPost.post.id}">
    Post Name: <input name="input[post][name]" />
    Post Person ID: <input type="hidden" name="input[group][personId]" defaultValue={data.currentPerson.id} />
    <button type="submit" colored>Submit</button>
  </Form>
);

NewPost.defaultProps = {
  data: {},
};

NewPost.propTypes = {
  data: PropTypes.obj,
};

export default compose(graphql(getCurrentUser))(NewPost);
```

Soo let's take a look at the first line of our Form. It contains the `mutation` query and a `redirectTo` field. This Form component will find all inputs/selects/checkboxes/etc within the form, grab their names as variables to plug in the variables into the graphql mutation. `redirectTo` allows you to quickly specify what page to go to next when the form post is successful. Often, you'll want to redirectTo a page with an id from the request. In order to do this, we allow for template variables to be embedded in the redirectTo string. These variables exactly reference the returned data from the mutation.

> Often when I'm writing these forms I'm referencing graphIQL or some other graphql IDE. This helps me figure out what the input variables should look like. Fervor includes a copy of graphIQL built in. 

### onSuccess, onFailure

Forms also allow you to manually handle what happens after the mutation finishes running.

```
const handleSuccess = (res) => {
  alert(res.data);
};
const handleFailure = (error) => {
  alert(error);
};

const CreatePost = () => (
  <Form mutation={createPost} onSuccess={handleSuccess} onFailure={handleFailure}>
   {...}
  </Form>
);
```

> IMPORTANT - if `onSuccess` is defined, `redirectTo` is disabled. Take a look at the section on [Manual Redirection](#manual-redirection) in order to perform a redirect after you handle a successful form submit.

## Styling

Fervor uses [.scss](http://sass-lang.com/) for styling. You can include sass files in any component, and Fervor will figure out how to merge and namespace everything for you.

You can include an `.scss` file by importing it, like this:

```
import { React } from 'fervor/lib';

import styles from './styles/todo.scss';

const DeleteButton = () => (
  <button className={styles.destroy} />
);
```

The scss file in question has a class in it named `destroy` and looks like this:

```
@import '../constants/index.scss';

.destroy {
  background: black;
  padding: $grid-unit * 2;
  color: white;
}
```

The reason you need to import this class name is because it's name will get transformed in order to avoid naming collisions. 

### Autoprefixing

Another feature we've added include "autoprefixing". For features like flexbox there is often a lot of boilerplate code to handle cross-browser support. In general, you won't need to worry about any browser specific prefixes while writing these style sheets, it will all be handled automatically.

### Global Styles

Sometimes you won't want your styles to get namespaced. In that case you'll want to use the `:global` keyword. For example:

```
.badge {
  :global(.mdl-chip) {
    line-height: 18px;
    height: 18px;
    vertical-align: middle;
    padding: 0px 6px;

    :global(.mdl-chip__text) {
      font-size: 9px;
      vertical-align: middle;
      display: inline-block;
    }
  }
}
```

In the above example, while `badge` will get namespaced `.mdl-chip` will not.

## Migrations

## Auth

## GraphQL Overrides

## Custom Middleware

## Custom Configuration

## Progressive Web Apps
