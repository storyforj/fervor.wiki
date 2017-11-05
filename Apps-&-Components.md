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
