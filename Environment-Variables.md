It is really easy to stash environment variables under the `.env` file located at the root of your app. All environment variables specified here will get loaded as soon as the app starts. Anything in `.env` should be safe to check-in you likely shouldn't check in any secrets here. 

In addition, if a `.env.personal` file exists, then those variables will also be appended. `.env.personal` should definitely not be checked into source control. This allows an environment to hold secrets without leaking into github.

If variables are specified in your terminal they will override anything in the `.env` files. This is generally how systems like Heroku work. If a variable is specified from Heroku they will override anything in `.env`.

> Important - you won't be able to access these variables in your `apps` or `components` folders without a custom Webpack config.

Here's an example webpack config that will pull selected environment variables into your client code:

```
// add the following to src/config/webpack.js
import webpack from 'webpack';

export default (config) => {
  config.plugins.push(new webpack.EnvironmentPlugin(['NODE_ENV', 'SOURCE_VERSION']));

  return config;
};
```