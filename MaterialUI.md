First, make sure to install material-ui@next (material-ui greater than 1.0), in order to support server side rendering properly. The full dependency list looks like `yarn add react-jss jss jss-preset-default material-ui@next material-ui-icons@next`

Copy paste the following code into `src/config/rendering.js` into your fervor project:

```
import { React, PropTypes } from 'fervor/lib';
import JssProvider from 'react-jss/lib/JssProvider';
import { SheetsRegistry } from 'react-jss/lib/jss';
import { create } from 'jss';
import preset from 'jss-preset-default';
import { MuiThemeProvider, createMuiTheme } from 'material-ui/styles';
import createGenerateClassName from 'material-ui/styles/createGenerateClassName';

const theme = createMuiTheme();

function getAppOptions() {
  const jss = create(preset());
  jss.options.createGenerateClassName = createGenerateClassName;
  const sheetsRegistry = new SheetsRegistry();

  return {
    theme,
    jss,
    sheetsRegistry,
  };
}

const ServerApp = ({ children, options }) => {
  const { sheetsRegistry, jss } = options;
  const t = options.theme;
  return (
    <JssProvider registry={sheetsRegistry} jss={jss}>
      <MuiThemeProvider theme={t} sheetsManager={new Map()}>
        {children}
      </MuiThemeProvider>
    </JssProvider>
  );
};
ServerApp.propTypes = {
  children: PropTypes.node.isRequired,
  options: PropTypes.object.isRequired,
};

/* eslint-disable react/no-danger */
function getAdditionalDocumentContent({ sheetsRegistry }) {
  return (
    <React.Fragment>
      <link href="https://fonts.googleapis.com/css?family=Roboto:300,400,500" rel="stylesheet" />
      <style
        id="jss-server-side"
        dangerouslySetInnerHTML={{ __html: sheetsRegistry.toString() }}
      />
    </React.Fragment>
  );
}
/* eslint-enable react/no-danger */
getAdditionalDocumentContent.propTypes = {
  sheetsRegistry: PropTypes.object.isRequired,
};

class SSRCleanup extends React.Component {
  componentDidMount() {
    const jssStyles = document.getElementById('jss-server-side');
    if (jssStyles && jssStyles.parentNode) {
      jssStyles.parentNode.removeChild(jssStyles);
    }
  }

  render() {
    return this.props.children;
  }
}
SSRCleanup.propTypes = {
  children: PropTypes.node.isRequired,
};

const ClientApp = ({ children }) => (
  <MuiThemeProvider theme={theme}>
    <SSRCleanup>{children}</SSRCleanup>
  </MuiThemeProvider>
);
ClientApp.propTypes = {
  children: PropTypes.node.isRequired,
};

export default {
  server: {
    getAdditionalDocumentContent,
    getAppOptions,
    App: ServerApp,
  },
  client: {
    App: ClientApp,
  },
};
```

Here's an example template component that leverages the Material UI AppBar:

```
import { Document, React, PropTypes } from 'fervor/lib';
import { withStyles } from 'material-ui/styles';
import AppBar from 'material-ui/AppBar';
import Toolbar from 'material-ui/Toolbar';
import Typography from 'material-ui/Typography';
import IconButton from 'material-ui/IconButton';
import MenuIcon from 'material-ui-icons/Menu';

import './template.scss';

const styles = {
  root: {
    width: '100%',
  },
  flex: {
    flex: 1,
  },
  menuButton: {
    marginLeft: -12,
    marginRight: 20,
  },
};


const Template = ({ children, classes, title }) => (
  <Document title={title}>
    <div className={classes.root}>
      <AppBar position="static">
        <Toolbar>
          <IconButton className={classes.menuButton} color="inherit" aria-label="Menu">
            <MenuIcon />
          </IconButton>
          <Typography type="title" color="inherit" className={classes.flex}>
            Title
          </Typography>
        </Toolbar>
      </AppBar>
      <div>
        {children}
      </div>
    </div>
  </Document>
);

Template.propTypes = {
  children: PropTypes.node.isRequired,
  classes: PropTypes.object.isRequired,
  title: PropTypes.string.isRequired,
};

export default withStyles(styles)(Template);
```

template.scss just contains some useful globals. It looks like this:

```
* {
  font-family: 'Roboto', sans-serif;
}

html, body {
  margin: 0;
  padding: 0;
}

```