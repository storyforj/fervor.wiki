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