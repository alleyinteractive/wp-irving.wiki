Install the [AMP plugin](https://wordpress.org/plugins/amp) to your site and enable it. Be sure to flush rewrites.

Within your Irving repo, follow the instructions for [Proxying Requests](https://github.com/alleyinteractive/irving/wiki/Proxying-Requests/), and proxy the AMP path:

`app.use('/amp/', passthrough);`

We hook into `template_redirect` early (at priority 9) to determine if we're dealing with an AMP endpoint and call `amp_render()` directly if so.

You should now be able to see the basic AMP template for your posts. You can enable additional post types within the AMP plugin settings.

If you wish to use a custom AMP template, create an `amp` folder within your theme and put a `single.php` template file within it. The [single.php template](https://github.com/ampproject/amp-wp/blob/master/templates/single.php) that is shipped with the plugin is a decent place to start.