Customizing models is pretty simple once you get the hang of it, but at first it can seem odd due to the fact that you need to figure out how Upmin Admin determines which partial to render. Because of this, the beginning of these docs is dedicated to how partials are chosen and rendered.

### The `up_render` method

Upmin Admin uses a custom render method to render.. well pretty much anything. You can see the source for this file here: https://github.com/upmin/upmin-admin-ruby/blob/master/lib/upmin/railties/render.rb

In short, what this method does is determine what it is trying to render, calls the appropriate `RenderHelpers` method to determine the options and partials, and then iterates through the partials until it finds one that exists. 


### Overriding/Customizing any Controllers, Views, or Partials

Upmin Admin is a Rails engine, which means that you can override any controller, view, or partial in your own application, and the engine will use your file instead of the default file. This means that customizing any view or partial is just a matter of figuring out the directory structure, and creating a file with the same name, in the same directory, and it will be used. Keep this in mind and you shouldn't have any problems customizing things.


### Attributes

Attributes are single pieces of data inside of a model. For example, `name` could be an attribute of the User class. If you would like to see a list of currently supported attribute types, you can [check here](https://github.com/upmin/upmin-admin-ruby/tree/master/app/views/upmin/partials/attributes).





# Customizing Model Views in upmin-admin

One of the most common things you will want to do with your admin pages is customize how things are displayed. Below we cover how everything is rendered in `upmin-admin`, as well as how to customize those views. You can also find videos demonstrating some customizations on [the Upmin website](https://www.upmin.com/admin-rails).


## Customizing Views

Customizing views in upmin-admin is designed to be easy and familiar. You don't need to learn Arbre or any other new language to create views - you simply edit partials that you are familiar with. By default upmin-admin uses [Haml](http://haml.info/) but you are free to use **erb**, or whatever else you are familiar with. Because we will be working with partials, the first thing we need to go over is the directory structure.

### Partials Folder Structure

upmin-admin expects all partials to be under the path `app/views/upmin/partials/`. Under this folder there are 6 subfolders for partials:

- `models` - This is where model partials are stored. eg `_user.html.erb` to render a User model.

- `attributes` - This is where attribute partials are stored. eg `_user_avatar.html.erb` to render a User's avatar.

- `actions` - This is where action partials are stored. eg `_shipment_refund.html.erb` to render the Shipment#refund method form.

- `associations` - This is where association partials are stored. eg `_user_orders` to render a User's orders list. These are currently not well documented, but work very similarly to other partials and we are always happy to help on [HipChat](http://www.hipchat.com/gvREostp6).

- `search_boxes` - This is where search box partials are stored. These are currently not well documented, but we are always happy to help on [HipChat](http://www.hipchat.com/gvREostp6).

- `search_results` - This is where search result partials are stored. eg `_product.html.erb` to render each product result for a product search.


### How Partials are Rendered

Partials are rendered using up_* helper methods that are injected into both  `ActionView` and `ActionController`. For a full list of these check out [`render.rb`](https://github.com/upmin/upmin-admin-ruby/blob/master/lib/upmin/railties/render.rb) and bug us on [HipChat](http://www.hipchat.com/gvREostp6) to finish the documentation for them :grinning:.


### How Partials are Selected

upmin-admin decides which partial to render in a deterministic fashion making it easy to predict which partial will be used for each attribute, model, search result, or anything else. You can see the source for this here: [`render_helpers.rb`](https://github.com/upmin/upmin-admin-ruby/blob/master/lib/upmin/railties/render_helpers.rb).

The basic gist is that a priority list is created for whatever is being rendered, and upmin-admin attempts the top partial on the list, and continues down it until it finally finds a partial that exists.


#### Model Partial Priority List

- `as:` option - This isn't documented well, but basically you can pass an `{as: "partial_name"}` option to the `up_model` render method, and it will try to use the partial at `app/views/upmin/partials/models/partial_name` first.

- `#{model_name}` - Whatever the model's class.name.underscore value is will be tried next. eg: SuperCoolModel would try using `app/views/upmin/partials/models/super_cool_model`.

- `model` - This is the default partial provided by upmin-admin to render any model. It can be customized however you see fit, or you can just use it for a reference on how we render attributes, actions, and associations inside a model. It is located at [`app/views/upmin/partials/models/_model.html.haml`](https://github.com/upmin/upmin-admin-ruby/blob/master/app/views/upmin/partials/models/_model.html.haml).



#### Attributes Partial Priority List

- `as:` option - This isn't documented well, but basically you can pass an `{as: "partial_name"}` option to the `up_attribute` render method, and it will try to use the partial at `app/views/upmin/partials/attributes/partial_name` first.

- `#{model_name}_#{attribute_name}` - eg: User#name would try using `app/views/upmin/partials/attributes/user_name`.

- `#{model_name}_#{attribute_type}` - eg: User#name would try using `app/views/upmin/partials/attributes/user_string` because name is a string. See the [`Upmin::Model#attribute_type`](https://github.com/upmin/upmin-admin-ruby/blob/master/lib/upmin/model.rb) method to see how attribute types are determined.

- `#{attribute_type}` - eg: User#name would try using `app/views/upmin/partials/attributes/string` because name is a string. See the [`Upmin::Model#attribute_type`](https://github.com/upmin/upmin-admin-ruby/blob/master/lib/upmin/model.rb) method to see how attribute types are determined.

- `unknown` - This is the default partial provided by upmin-admin to render any data type that doesn't have it's own partial. upmin-admin also provides some partials for common data types, like string, datetime, and a few others so this isn't use all the time by default.


#### Actions Partial Priority List

- `as:` option - This isn't documented well, but basically you can pass an `{as: "partial_name"}` option to the `up_action` render method, and it will try to use the partial at `app/views/upmin/partials/actions/partial_name` first.

- `#{model_name}_#{action_name}` - eg: Order#refund would try using `app/views/upmin/partials/actions/order_refund`.

- `#{action_name}` - eg: Order#refund would try using `app/views/upmin/partials/actions/refund`.

- `action` - This is the default partial provided by upmin-admin to render any action that doesn't have it's own partial.



#### Associations Partial Priority List

TODO(jon): Add association partial priority list.



#### Search Boxes Partial Priority List

TODO(jon): Add search boxes partial priority list.



#### Search Results Partial Priority List

These are broken into 2 priorty lists - the collection of results and the indivudual result objects. eg the default "results" partial is used to render a bunch of individual "result" partials. Both are these are stored under `app/views/upmin/partials/search_results/`.


##### Search Results Collection Partial Priority List

- `as:` option - This isn't documented well, but basically you can pass an `{as: "partial_name"}` option to the `up_search_results` render method, and it will try to use the partial at `app/views/upmin/partials/search_results/partial_name` first.

- `#{model_name.pluralize}` - eg: Order results would try using `app/views/upmin/partials/search_results/orders`.

- `results` - This is the default partial provided by upmin-admin to render any search results collection that doesn't have it's own partial.


##### Search Results Singleton Partial Priority List

- `as:` option - This isn't documented well, but basically you can pass an `{as: "partial_name"}` option to the `up_search_results` render method, and it will try to use the partial at `app/views/upmin/partials/search_results/partial_name` first.

- `#{model_name}` - eg: Individual orders in a search collection would try using `app/views/upmin/partials/search_results/order`.

- `results` - This is the default partial provided by upmin-admin to render any search results collection that doesn't have it's own partial.

