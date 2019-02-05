It is really easy to stash environment variables under the `.env` file located at the root of your app. All environment variables specified here will get loaded as soon as the app starts. In addition, if a `.env.personal` file exists, then those variables will also be appended. `.env.personal` should definitely not be checked into source control. If any variables are specified in your terminal will override these variables. Feel free to check this in, with the assumption that your production/staging environments will likely have variables loaded in terminal in some other way.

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