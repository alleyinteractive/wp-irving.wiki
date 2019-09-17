## What is Google AMP?
> AMP is a web component framework and a website publishing technology developed by Google which has the mission to "provide a user-first format for web content"

[Wikipedia](https://en.wikipedia.org/wiki/Accelerated_Mobile_Pages)

# Setup
Install the [AMP plugin](https://wordpress.org/plugins/amp) to your site and enable it. Be sure to flush rewrites.

Within your Irving repo, follow the instructions for [Proxying Requests](https://github.com/alleyinteractive/irving/wiki/Proxying-Requests/), and proxy the AMP path:

`app.use('*/amp/', passthrough);`

We hook into `template_redirect` early (at priority 9) to determine if we're dealing with an AMP endpoint and call `amp_render()` directly if so.

## Templating

You should now be able to see the basic AMP template for your posts. You can enable additional post types within the AMP plugin settings.

If you wish to use a custom AMP template, create an `amp` folder within your theme and put a `single.php` template file within it. The [single.php template](https://github.com/ampproject/amp-wp/blob/master/templates/single.php) that is shipped with the plugin is a decent place to start.

## Meta tag

You will also need to make the AMP version of posts discoverable by [adding a `<link>` tag](https://amp.dev/documentation/guides-and-tutorials/optimize-and-measure/discovery?referrer=ampproject.org) in the `<head>`. If you are using WP Components, the `Head` component has an `add_link()` method you can use, e.g.

```php
$head = new \WP_Components\Head();
$head->add_link( 'amphtml', get_permalink( $head->get_post_id() ) . 'amp/' );
```

## Validation

It's important that your AMP pages pass [the validator](https://validator.ampproject.org/). There's a [Chrome extension](https://chrome.google.com/webstore/detail/amp-validator/nmoffdblmcmgeicmolmhobpoocbbmknc) to help keep this top of mind.