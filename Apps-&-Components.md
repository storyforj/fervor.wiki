2 of the folders included when you use `fervor create` are apps and components. Both of these folders store React components. Components is used as a place to define shared components (across your apps), and Apps is used to house your Apps specific code. The Fervor way is to store any components that you think will be "uncommon" in the apps folder.

One helpful component that Fervor offers is the "Meta" component.

### Meta

The Meta component, helps you change the title of the page. In addition, it lets you add other content to the `<head>`. Here's an example:

```
import { Document, React, PropTypes } from 'fervor/lib';

const Template = ({ children, title }) => (
  <React.Fragment>
    <Meta>
      <title>{title}</title>
      <script src="...." />
    </Meta>
    { children }
  </React.Fragment>
```

The above shows off a common component called "Template". Template is the kind of component you'd store in the `components` folder. Our Template component, uses "Meta" to change the title. For more information on how to use "Meta" checkout the Helmet component from https://github.com/nfl/react-helmet. We renamed it in Fervor in case we ever decide to replace it.
