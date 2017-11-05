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