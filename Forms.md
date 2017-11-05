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