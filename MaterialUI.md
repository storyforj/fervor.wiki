First, make sure to install @material-ui/core. The full dependency list looks like `yarn add react-jss@^8.1.0 jss @material-ui/core @material-ui/icons`

Copy paste the following code into `src/config/rendering.js` into your fervor project:

```
import { React, PropTypes } from 'fervor/lib';
import JssProvider from 'react-jss/lib/JssProvider';
import { SheetsRegistry } from 'react-jss/lib/jss';
import { create } from 'jss';
import { MuiThemeProvider, createMuiTheme, createGenerateClassName, jssPreset } from '@material-ui/core/styles';

const theme = createMuiTheme();

// gets called once per request
function getAppOptions() {
  const jss = create({
    ...jssPreset(),
  });
  jss.options.createGenerateClassName = createGenerateClassName;
  const sheetsRegistry = new SheetsRegistry();
  const sheetsManager = new Map();

  return {
    theme,
    jss,
    sheetsRegistry,
    sheetsManager,
  };
}

const ServerApp = ({ children, options, disableStylesGeneration }) => {
  const { sheetsRegistry, jss, sheetsManager, generateClassName } = options;
  return (
    <JssProvider jss={jss} registry={sheetsRegistry}>
      <MuiThemeProvider theme={options.theme} sheetsManager={sheetsManager} disableStylesGeneration={disableStylesGeneration}>
        {children}
      </MuiThemeProvider>
    </JssProvider>
  );
};
ServerApp.propTypes = {
  disableStylesGeneration: PropTypes.bool.isRequired,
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

// gets called once per page load
function getClientAppOptions() {
  const jss = create({
    ...jssPreset(),
  });
  jss.options.createGenerateClassName = createGenerateClassName;
  return {
    theme,
    jss,
    generateClassName: createGenerateClassName({ }),
    sheetsManager: new Map(),
  };
}

const ClientApp = ({ appOptions, children }) => (
  <JssProvider jss={appOptions.jss}>
    <MuiThemeProvider theme={appOptions.theme} sheetsManager={appOptions.sheetsManager}>
      <SSRCleanup>{children}</SSRCleanup>
    </MuiThemeProvider>
  </JssProvider>
);
ClientApp.propTypes = {
  appOptions: PropTypes.object.isRequired,
  children: PropTypes.node.isRequired,
};
export default {
  server: {
    getAdditionalDocumentContent,
    getAppOptions,
    App: ServerApp,
  },
  client: {
    getAppOptions: getClientAppOptions,
    App: ClientApp,
  },
};
```

Here's an example template component that leverages the Material UI AppBar:

```
import { Meta, React, PropTypes } from 'fervor/lib';
import { withStyles } from '@material-ui/core/styles';
import AppBar from '@material-ui/core/AppBar';
import CssBaseline from '@material-ui/core/CssBaseline';
import Toolbar from '@material-ui/core/Toolbar';
import Typography from '@material-ui/core/Typography';
import IconButton from '@material-ui/core/IconButton';
import MenuIcon from '@material-ui/icons/Menu';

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
  <React.Fragment>
    <Meta>
      <title>{title}</title>
      <style>{ `html, body { margin: 0; padding: 0; } `}</style>
    </Meta>
    <CssBaseline />
    <div className={classes.root}>
      <AppBar position="static">
        <Toolbar>
          <IconButton className={classes.menuButton} color="inherit" aria-label="Menu">
            <MenuIcon />
          </IconButton>
          <Typography type="title" color="inherit" className={classes.flex}>
            {title}
          </Typography>
        </Toolbar>
      </AppBar>
      <div>
        {children}
      </div>
    </div>
  </React.Fragment>
);

Template.propTypes = {
  children: PropTypes.node.isRequired,
  classes: PropTypes.object.isRequired,
  title: PropTypes.string.isRequired,
};

export default withStyles(styles)(Template);
```