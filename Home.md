# Getting Started with Upmin Admin

## Demo Videos

**NOTE** - The videos are currently outdated, and are only relevant for versions below `0.1.0`. Please refer to the docs for recent releases until we get them updated.

If you want to check out some videos demonstrating Upmin Admin, most of the mmajor features, and a few tutorials on customization you can do so here: [https://www.upmin.com/admin-rails](https://www.upmin.com/admin-rails).


## Installation

Installing `upmin-admin` is incredibly easy. Simple add the gem to your `Gemfile`:

```ruby
gem 'upmin-admin'
```

And then mount the engine in your `routes.rb` file:

```ruby
mount Upmin::Engine => '/admin'
```

If you already have routes pointing to `/admin` you can use any path you want, for example you could use the following instead:

```ruby
mount Upmin::Engine => '/ice-ice-baby'
```

And you would access your admin page at `localhost:3000/ice-ice-baby` or `yoursite.com/ice-ice-baby`.

If your Rails application uses [will_paginate](https://github.com/mislav/will_paginate), Upmin Admin will use this instead of [Kaminari](https://github.com/amatsuda/kaminari#kaminari---). Upmin Admin uses [Bootstrap](http://getbootstrap.com) for styling, so to style the pagination correctly for will_paginate, you should add the following to your Rails application's Gemfile:

```ruby
gem 'will_paginate-bootstrap'
```

This won't impact the styling of your Rails application (unless you choose to use it, in which case please refer to the will_paginate-bootstrap [documentation](https://github.com/bootstrap-ruby/will_paginate-bootstrap#will_paginate-bootstrap) for details).


## Customization

Almost everything inside of Upmin Admin can be customized, but sadly most of it isn't documented yet. If you can't figure out how to customize something please [create an issue](https://github.com/upmin/upmin-admin-ruby/issues) and we will try to help out and update the docs. Here are the documented ways to customize things:

- [Configurations](Configurations) - This is used to customize things like which models are shown in Upmin Admin.
- [Models](Customizing-Models)
- [Views](Customizing-Views)


## Going Forward

Upmin Admin is new. It has been live for less than a few months, so there are going to be things missing. If you want to make it better, get involved and [create issues](https://github.com/upmin/upmin-admin-ruby/issues) when you find bugs or want new features, and [contribute](Contribute) with pull requests.

The major features that are being worked on now are:

1. Mongoid support
2. Fixing bugs as we find them
3. Adding widgets
4. Implementing the dashboard


## Support & Feedback

We are always looking for feedback and suggestions. We prefer that you create a GitHub issue, but you can use any of the following to contact us:

Email - [support+admin@upmin.com](support+admin@upmin.com)

Twitter - [@UpminSupport](https://twitter.com/upminsupport)

GitHub - [Create an Issue](https://github.com/upmin/upmin-admin-ruby/issues)

Please note that this is an open source project, and we can't always respond immediately, but we do try to respond to all inquiries within 24 hours and are usually much faster to respond.