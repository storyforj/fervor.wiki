Integration with Heroku is pretty cake. Check out the [TodoMVC](https://github.com/fervorous/fervor-todo-mvc) example to see a working example. 

In short, you mainly need to do the following:

1. Setup heroku as a remote in git (as normal)
2. Add `"heroku-postbuild": "fervor migrate:latest; fervor build",` to scripts in package.json
3. Make sure your start script reads `"start": "fervor start",`
4. Make sure DATABASE_URL is defined in heroku

> IMPORTANT: Roles/Permissions/Policies will not work using Heroku's built in postgres. To use those features you must connect to an AWS RDS Postgres instance (or another Postgres provider). In addition, the paid version of Heroku **requires** SSL. To connect to a DB using SSL with Fervor set `DATABASE_USE_SSL` to `true` in your Heroku environment variables.

# RDS

I believe RDS is particularly useful to leverage some features. You should mainly follow this article - https://devcenter.heroku.com/articles/amazon-rds when trying to set it up. I also found this stackoverflow article helpful for the RDS side - https://stackoverflow.com/questions/35247347/point-heroku-application-to-aws-rds-database

Essentially: You must deploy a cert file, and include the location of the cert as a query param of the DATABASE_URL. I'd recommend configuring that in Heroku's secrets management system. Your database URL will look something like - `postgresql://username:password@aws-endpoint.com:5432/database?sslmode=verify-full&sslrootcert=config/rds-combined-ca-bundle.pem`.

In regards to actually setting up an RDS instance, you must make it publicly accessible. Other than that, I have no specific recommendations other than - be careful, you don't want to accidentally click something and charge yourself $500 a month.