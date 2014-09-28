If you want to add a link back to your main app within the Dashboard, you can't just use `link_to root_path`.

That defaults to the dashboard root path, because Upmin is a Rails Engine.

To accomplish that, just simply do:

````ruby
link_to "Main App", main_app.root_path
````

That's it.
