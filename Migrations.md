We use [knex](http://knexjs.org/) for our migration system. We automatically configure it for you and consolidate the CLI commands under Fervor so you don't need to memorize too many other tools.

Here's a snippet from the `fervor help` command on what migration commands you can run:

```
migrate:latest - Runs all migrations
migrate:make - Creates a new migration
migrate:rollback - Rollback the last group of migrations
```

Running `fervor migrate:make todos`, will auto generate a file under the `migrations` folder. Here's an example migration file:

```
// db is an instance of knex
exports.up = function(db, Promise) {
  return Promise.all([
    db.schema.createTable('todo', function(table) {
      table.increments();
      table.string('name').notNull().defaultTo('');
      table.boolean('completed').notNull().defaultTo(false);
      table.timestamps(true, true);
    }),
  ]);
};

exports.down = function(db, Promise) {
  return Promise.all([
    db.schema.dropTable('todo'),
  ]);
};
```

Once you're happy with your migration, you should run `fervor migrate:latest`. This will run the migration and report back if there are any errors. Now, after you start the Fervor server back up you'll notice a bunch of entries in the graphql schema. Visit `http://localhost:3000/admin/graphiql` and check out the docs, or try to autocomplete your way into a query or mutation!

> You'll need to read through the knex documentation for more details on how to create tables. We'll try to share examples as often as possible to help you get started. Feel free to [join our gitter community](https://gitter.im/fervorous/fervor) to ask for help.