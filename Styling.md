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