Integration with Heroku is pretty cake. Check out the [TodoMVC](https://github.com/fervorous/fervor-todo-mvc) example to see a working example. 

In short, you mainly need to do the following:

1. Setup heroku as a remote in git (as normal)
2. Add `"heroku-postbuild": "fervor migrate:latest; fervor build",` to scripts in package.json
3. Make sure your start script reads `"start": "fervor start",`
4. Make sure DATABASE_URL is defined in heroku

> IMPORTANT: Roles/Permissions require a paid instance of Heroku. In addition, the paid version of Heroku **requires** SSL. To connect to a DB using SSL with Fervor set `DATABASE_USE_SSL` to `true` in your Heroku environment variables.