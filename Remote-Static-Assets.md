This doc is about uploading your static assets (js, css files) to something like Amazon Web Services S3 or Google Cloud Storage using Fervor. This is especially useful when using cloud services to host a Fervor app, with a CDN in front. Without doing something like this, you may run into files going missing between deployments. This is especially true with cloudflare.

For the purposes of this example. I'll pick s3.

There are 2 components to this:
1. A custom Webpack configuration
2. (Optionally/Recommended) a proxy middleware

Step 1: Add a webpack config that looks like this - src/config/webpack.js

```
import WebpackS3Plugin from 'webpack-s3-plugin';
import dotenv from 'dotenv';

const version = () => return process.env.SOURCE_VERSION;

dotenv.config();

export default (config) => {
  if (process.env.NODE_ENV === 'production') {
    const sha = version();
    config.output.publicPath = `/remote-static/${sha}/`;
    config.plugins.push(
      new WebpackS3Plugin({
        s3Options: {
          accessKeyId: process.env.AWS_ID,
          secretAccessKey: process.env.AWS_SECRET,
          region: 'us-east-1',
        },
        s3UploadOptions: {
          Bucket: process.env.STATIC_ASSET_S3_BUCKET,
          ACL: 'public-read',
        },
        basePathTransform: version,
      }),
    );
  }

  return config;
};
```

The above code does a few things 
1. It changes the public path for our webpack config to route that we'll later use for our proxy middleware
2. It appends a webpack-s3 uploader plugin to our webpack config that auto uploads based on our settings
3. We give the uploader a function (basePathTransform) which will cause all uploads to be added into a specific folder within s3.

Notes: It is recommended that you don't store AWS_ID or AWS_SECRET in your repo. If your using Heroku (or something like Heroku) it is recommended that secrets come from there. Of course, this is all optional.

Step 2: add a proxy middleware - src/middleware/index.js

```
import fetch from 'isomorphic-fetch';
import KoaRouter from 'koa-router';

function getBuildFiles(url) {
  return fetch(url).then((res) => res.text());
}

export default async ({ app, options }) => {
  const router = new KoaRouter();

  if (process.env.NODE_ENV === 'production') {
    router.get('/remote-static/*', async (ctx) => {
      const path = ctx.path.replace('/remote-static/', '');
      const body = await getBuildFiles(`${process.env.STATIC_ASSET_S3_URL}${process.env.STATIC_ASSET_S3_BUCKET}/${path}`);

      if (ctx.path.endsWith('.css')) {
        ctx.response.type = 'text/css';
      }
      if (ctx.path.endsWith('.js')) {
        ctx.response.type = 'application/javascript';
      }
      if (ctx.path.endsWith('.json')) {
        ctx.response.type = 'application/json';
      }

      ctx.response.body = body;
    });
  }
  app.use(router.routes());
};
```

The custom middleware in fervor gets passed an "app" object. Under the hood this is just koa. What we're doing here, is in production only we're adding a "remote-static" end point. Whenever that end point is called we make a request to our remote files. By default koa sets the content-type of strings to 'text/plain'. As a result, CSS files (and eventually JS files) would not load properly in production without explicitly setting the content type.