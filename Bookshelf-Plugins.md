All Bookshelf plugins exist at `config/bookshelf.js`. To add a new plugin, such as `bookshelf-json-columns`, use `yarn` to install the plugin, then `require` that plugin where the other plugins are imported. Don't forget to register the plugin by using `bookshelf.plugin(myFancyPlugin)`!

Note that some plugins, such as `good`, actually have their own configuration, which can be found in the `config/` directory. The differences here are that `good` belongs to the Hapi configuration, whereas `bookshelf-paranoia` belong to Bookshelf itself.

A sample `bookshelf.js` config file will look something like this:

```js
module.exports = (() => {
  const knexfile = require("./Knexfile");
  const knex = require("knex")(knexfile);
  const bookshelfParanoia = require("bookshelf-paranoia");
  const bookshelfBcrypt = require("bookshelf-bcrypt");
  const bookshelf = require("bookshelf")(knex);

  bookshelf.plugin("registry");
  bookshelf.plugin("visibility");
  bookshelf.plugin("virtuals");
  bookshelf.plugin("pagination");
  bookshelf.plugin(bookshelfParanoia);
  bookshelf.plugin(bookshelfBcrypt, { rounds: 12 });

  return bookshelf;
})();
```