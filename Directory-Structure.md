This page outlines the style for project directories

# config

The config directory contains several items, such as our `bookshelf.js` config file, and our `Knexfile.js`, which is used by knex in the aid of creating migrations and other SQL things. Other items you'll find here are our `Hapi` server register components, such as `good`.

# controllers

Controllers are actually where the API endpoints exist, using `module.exports`. Along with the endpoint, the handler method also exists in each file. For example, our `controllers/users/post.js` controller makes a call to `lib/users/service.js`. The idea here is for separation of concern.

# helpers

The `helpers` directory has some code that I didn't really know where to put, but were actually so useful that I ended up calling them what they are. In this directory lie extensions for query building, our custom error handler, and custom response handler. Functional tools that add a lot of value to your project that aren't quite ready for `node_modules` will probably exist here, but you should actually consider creating your own Node package to keep things as modular and independent as possible.

# lib

Okay, so this is a big one. When starting working on this API several years ago, I ran into the issue that I just wouldn't know where anything is. I wasn't all that experienced in backend technologies, so I just had to run with whatever I was told, and hope for the best. One of the cool things about this directory set up is that if you wanted to look for the `authentication service`, or the `users post validator`, you would literally find it in `lib/authentication/service.js` and `lib/users/post/validator.js` respectively. This makes for rather verbose directory names, but your ability to find things becomes a standard in that you know by saying what you're looking for where it will actually be located. That is the lib folder.

Along with verbose directory names, you will find the `services` and `validators` of our `controllers`. What this means is when `controllers/users/post.js` is run, it will make an external call to `lib/users/service.js`, and run the `createUser` method in that module's export, as that controller's `handler` method. It will also make an external call to `lib/users/post/validator` to validate the incoming stream of data. I call it a stream because _it actually is sent as a Buffer_.

# migrations

Your migrations directory is where `knex` will store new migrations, created by the following command:

```sh
yarn knex migrate:make create_new_migration
```

# models

For once, this directory actually means what it says. I can't begin to count how many projects I've worked on where a model wasn't actually a `model`. In Express, a model is actually coerced to a `schema`, which is painfully misleading when you come from a background of running your own migrations. __*Models and schemas are NOT the same thing*__.

The models that exist here are actually the _singular_ of what the table name will be called. I know there is a lot of debate over whether a table name should be singular or plural. For users, I always pluralize it to avoid the naming conflict, and to maintain that standard, I will often do the same. If you're fine with calls to `public.user`, then you're free to keep things singular and not weird. An example would be `SELECT * from public.user WHERE ...`.

Most models don't need any configuration aside from their relations to one another, the custom error thrown, and the `tableName` it references, but will always need to `extend` the base model. For example, let's add a relation between `User`, and a new model called `Role`.

```js
const BaseModel = require("./base");
// all other requires here...

module.exports = Bookshelf.model("User", BaseModel.extend({
  // ...

  roles() {
    return this.hasMany("Role");
  },
});
```

# test

Please refer to the Test page in the sidebar