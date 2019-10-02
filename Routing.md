Information about how we recommend setting up routing in a WP Irving project.

By default, WP Irving doesn't return any API data. You can hook into `wp_irving_components_route` to parse a route and return exactly what you need to render.

# Homepage Example
If we want to define the components for the homepage, we can use `$query` and `$path` to target the homepage route.

In this example, we're ensuring that `$path` is `/` or empty, which means we're on the homepage.

```php
/**
 * Setup wrapper for Irving.
 *
 * @package Irving
 */

namespace Irving;

use WP_Irving\Component;

/**
 * Homepage.
 *
 * @param  array    $response Endpoint response.
 * @param  WP_Query $query    Endpoint query.
 * @param  string   $context  Endpoint context.
 * @param  string   $path     Endpoint path.
 * @return array Endpoint response.
 */
function homepage_components( $response, $query, $context, $path ) {
	if ( $path === '/' || $path === '' ) {
		$response = [
			Component\admin_bar(),
			Component\post_wrapper(
				[
					'children' => [
						Component\content_grid()
							->set_children_by_post_ids( wp_list_pluck( $query->posts, 'id' ) ),
					],
				]
			),
		];
	}
	return $response;
}
add_filter( 'wp_irving_components_route', __NAMESPACE__ . '\homepage_components', 10, 4 );
```