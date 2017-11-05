In order to both get all the latest and greatest features and make coding quick/easy Fervor requires some amount of predictability. By supplying a routing system and predictable Forms we can render and process code server side and client-side. By supplying, migrations, PostgraphQL and auth features we can more easily server side render and we can more easily allow developers to just get up and running quickly. While we have made many of these decisions almost all of them are reversible. We very much like the "batteries included but replaceable" philosophy. At the end of this guide we'll describe how you could override almost any of our built in configurations.

* [Routing](#routing)
* [Components](#components)
* [Forms](#forms)
* [Styling](#styling)
* [Static Assets](#static-assets)
* [Migrations](#migrations)
* [Auth](#auth)
* [GraphQL](#graphql)
* [Local State](#local-state)
* [Environment Variables](#environment-variables)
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
)(GotoExample);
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

### refetchQueries

When you have a form that doesn't change pages you may often want to use `refetchQueries`. It works by letting you specify another query that should get updated. 

The following snippet is from the [todo-mvc example](https://github.com/fervorous/fervor-todo-mvc/blob/master/src/apps/TodoMVC/CreateTodo.js)

```
<Form
  mutation={createGoal}
  onKeyPress={this.onKeyPress}
  refetchQueries={[{ query: allGoals }]}
>
  <input
    name="create[goal][name]"
    className={styles.newTodo}
    placeholder="What needs to be done?"
    autoFocus=""
  />
</Form>
```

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

## Static Assets

By default, anything file under `assets` in the root of your app will be served via `/assets` on your server. Pretty straightforward, but it's definitely worth mentioning.

## Migrations

We use [knex](http://knexjs.org/) for our migration system. We automatically configure it for you and consolidate the CLI commands under Fervor so you don't need to memorize too many other tools.

Here's a snippet from the `fervor help` command on what migration commands you can run:

```
migrate:latest - Runs all migrations
migrate:make - Creates a new migration
migrate:rollback - Rollback the last group of migrations
```

Running `fervor migrate:make todos`, will auto generate a file under the `migrations` folder. Here's an example migration file:

```
// db is an instance of knex
exports.up = function(db, Promise) {
  return Promise.all([
    db.schema.createTable('todo', function(table) {
      table.increments();
      table.string('name').notNull().defaultTo('');
      table.boolean('completed').notNull().defaultTo(false);
      table.timestamps(true, true);
    }),
  ]);
};

exports.down = function(db, Promise) {
  return Promise.all([
    db.schema.dropTable('todo'),
  ]);
};
```

Once you're happy with your migration, you should run `fervor migrate:latest`. This will run the migration and report back if there are any errors. Now, after you start the Fervor server back up you'll notice a bunch of entries in the graphql schema. Visit `http://localhost:3000/admin/graphiql` and check out the docs, or try to autocomplete your way into a query or mutation!

> You'll need to read through the knex documentation for more details on how to create tables. We'll try to share examples as often as possible to help you get started. Feel free to [join our gitter community](https://gitter.im/fervorous/fervor) to ask for help.

## Auth

Auth can entirely be handled within a Postgres migration. [Here is a full example](https://gist.github.com/parris/3f0b23796b7d8490613c0cef6dfd8c48), which includes migrations and Login/Register apps. 

One big highlight to mention is how login works.

```
const onSuccess = (res) => {
  clientCookies.set('authJWT', res.data.authenticate.jwtToken);
};

export default () => (
  <Template title="Login">
    <article className={styles.article}>
      <Form mutation={authenticate} onSuccess={onSuccess}>
        <input name="login[email]" placeholder="Email" />
        <input name="login[password]" type="password" placeholder="password" />
        <button type="submit">Submit</button>
      </Form>
    </article>
  </Template>
);
```

In this example, we set a cookie named `authJWT`. `authJWT` is a special cookie that is referenced by Fervor. When a graphql request comes in with a `authJWT` cookie we pass it in to [Postgraphile](https://www.graphile.org/postgraphile). Postgraphile (aka Postgraphql) will decrypt the JWT, pass it into Postgres and let you use it when making queries. This allows you to manage row-level-permissions effectively in Postgres. 

> Once your APIs are protected by row level permissions graphiql will not be able to access them. I recommend logging in via graphiql, then taking the resulting JWT and using something like [ModHeader](https://chrome.google.com/webstore/detail/modheader/idgpnmonknjnojddfkpgkljpfnnfcklj). The name of the header should be `Authorization` the value should read `Bearer jwt_here`.

## GraphQL

As mentioned previously we rely on [Postgraphile](https://www.graphile.org/postgraphile) to handle much of our GraphQL integration. Another resource to look at is [Apollo](https://www.apollographql.com/docs/react/), which we have built many of our systems on top of as well. In this section, we plan to talk about how to extend graphql to do whatever you want it to.

Once common case is when you don't want to fully expose all your database columns to some end users. In that case you can modify the `graph/index.js` file like so:

```
function removePrivateQueries(builder) {
  builder.hook('GraphQLObjectType:fields', (fields, _, { scope: { isRootQuery } }) => {
    if (!isRootQuery) { return fields; }
    delete fields.allPeople;

    return fields;
  });
}

function removePrivateMutations(builder) {
  builder.hook('GraphQLObjectType:fields', (spec) => {
    delete spec.createPerson;
    delete spec.deletePerson;
    delete spec.deletePersonById;

    return spec;
  });
}

export default () => ({
  graphiql: true,
  graphiqlRoute: '/admin/graphiql',
  pgDefaultRole: 'mysite_anonymous',
  jwtSecret: process.env.JWT_SECRET,
  jwtPgTypeIdentifier: 'public.jwt_token',
  appendPlugins: [removePrivateMutations, removePrivateQueries],
});
```

This ends up removing a few fields and the ability to manually add/remove people. It is, after-all, very likely this behavior doesn't make sense to provide CRUD for user. As a result of this, you may wonder... well how would it be possible to add a custom query or mutation. Here is an example:

```
function sendInvitation(builder) {
  builder.hook('GraphQLObjectType:fields',
  (
    fields,
    { extend, getTypeByName, newWithHooks, graphql },
    { scope: { isRootMutation } },
  ) => {
    if (!isRootMutation) {
      return fields;
    }

    const InvitationPayload = newWithHooks(
      graphql.GraphQLObjectType,
      {
        name: 'InvitationPayload',
        fields: () => ({
          success: {
            type: graphql.GraphQLBoolean,
            description: 'A description here',
          },
        }),
      },
      {},
    );

    return extend(fields, {
      sendInvitation: {
        type: GroupInvitationPayload,
        args: {
          groupId: {
            type: graphql.GraphQLInt,
            description: 'The id of the shared object.',
          },
          emailAddresses: {
            type: graphql.GraphQLString,
            description: 'A comma seperate list of email addresses to be sent the invites.',
          },
        },
        async resolve(_, { emailAddresses, groupId }) {});
          // do some stuff
          return { success: true };
        },
      },
    });
  });
}
```

The resolve function gets called when a valid mutation named sendInvitation is requested. 

> For now, we are unable to access the `authJWT` from here. Postgraphile is working on fixing this. So we recommend either passing authJWT directly into the mutation variables OR creating the function in a migration.

For some other simple examples of extending the graphql schema, check out our [todomvc example](https://github.com/fervorous/fervor-todo-mvc/blob/master/src/graph/index.js)

## Local State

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

## Environment Variables

It is really easy to stash environment variables under the `.env` file located at the root of your app. All environment variables specified here will get loaded as soon as the app starts. If any variables are specified in your terminal will override these variables; therefore, this .env file is primarily useful for developer environments. Feel free to check this in, with the assumption that your production/staging environments will likely have variables loaded in terminal in some other way.

> Important - you won't be able to access these variables in your `apps` or `components` folders without a custom Webpack config.

## Custom Middleware

Fervor uses [Koa](http://koajs.com/) under the hood. Koa is a server that provides a nice middleware interface. Sometimes, you'll want to supply custom middleware. Perhaps you want to serve something custom from some URL, and it doesn't make sense to use React. One example might be when you need to serve a XML for some 3rd party. In those cases you'll want to create either a file called `src/middleware/index.js` or `src/middleware.js`.

Here's an example middleware file:

```
import KoaRouter from 'koa-router';

const helloWorld = () => {
  const router = new KoaRouter();

  router.get('/hello-world', async (ctx) => {
    ctx.body = 'Hello World';
  });

  return router.routes();
};

export default ({ app }) => {
  app.use(helloWorld());
};
```

> I'd recommend using this very wisely. With great power comes great responsibility. You could totally prevent Router or GraphQL routes from working if you override them using this functionality.

## Custom Configuration

We use Babel and Webpack in order to use modern JavaScript features. You could override the default Babel and Webpack settings if so desired by adding a `src/config/babel.js` or `src/config/webpack.js` file.

Here's an example where we allow for `.css` files. This is useful if there is a css file you want to load from node_modules.

```
// src/config/babel.js
module.exports.default = (config, isServer) => {
  if (isServer) {
    config.plugins[0][1].extensions.push('.css');
  }

  return config;
};
```
```
// src/config/webpack.js
export default (config) => {
  config.module.loaders.push({
    test: /\.css$/,
    loaders: [
      'style-loader', 'css-loader',
    ],
  });

  return config;
};
```

Essentially, we pass our full config over to you, and let you replace whatever parts you choose to. 

**Warning Untested** - Here's an example that could let you switch out replace `react` with `preact`

```
// src/config/webpack.js
export default (config) => {
  config.resolve = {
    alias: {
      'react': 'preact-compat',
      'react-dom': 'preact-compat',
      // Not necessary unless you consume a module using `createClass`
      'create-react-class': 'preact-compat/lib/create-react-class'
     }
  };

  return config;
};
```

## Progressive Web Apps

By default, much work has been done on Fervor in order to make it "Progressive Web App" ready. Much of these optimizations are made around performance. Fervor apps automatically come with a manifest file (src/config/appmanifest.json). We recommend modifying everything within that file for your own app. The icons specified can be stored under the `/assets` folder.
