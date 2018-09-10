Setting up jest requires a little bit of configuration. We may in the future build in support/tools to set this up out of the box. For now, I decided to just document how we do this at StoryForj.


1. Install Jest `yarn add --dev babel-jest babel-core regenerator-runtime`
2. Setup package.json. It should look something like:

```
"jest": {
  "transform": {
    "^.+\\.js$": "<rootDir>/src/utils/unitTests/jestTransform.js"
  }
},
```

3. Add a file called 'jestTransform' which instructs babel-jest to use settings built in to Fervor:

```
const path = require('path');

/* eslint-disable-next-line */
module.exports = require('babel-jest').createTransformer(
  require('fervor/lib/config/babelrcHelper').default(
    true,
    path.resolve(__dirname, '..', '..', '..'),
    true,
  ),
);
```

4. Start writing those tests

That's it really. Everything else is typical of how Jest normally works.

## Resources

Here are some helpful docs/libraries to check out:

1. [Jest](https://jestjs.io/)
2. [Apollo's MockProvider Docs](https://www.apollographql.com/docs/guides/testing-react-components.html)
3. [Enzyme](http://airbnb.io/enzyme/)