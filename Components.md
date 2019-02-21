WP Irving replicates the same format as components in React. Every API request returns an array of component objects, which describe the components, their positions, and its state. Using this information, Irving is able render any layout or configuration.

## Component Shape
Every component has three top-level keys, `name`, `config`, and `children`.

### Name - String
Name is the unique slug that corresponds to the React component. This is how Irving decides which component to render.

### Config - Object
Data for the component is passed using `config`. These values will be available in the React component via `props`.

### Children - Array
Any elements you want to render as children to the current component can be passed into the `children` array.

If we wanted to render a newsletter component in Irving, and pass it `heading` and `button_label` values into the component's props, it would look like this,
`
{
	name: "newsletter",
	config: {
		heading: "Newsletter",
		button_label: "Subscribe"
	},
	children: []
}
`

## Examples 
If we wanted to render for the first time, we'd want to include the header and footer using [Contexts](#Contexts).

```php
/**
 * Setup wrapper for Irving.
 *
 * @package Irving
 */

namespace Irving;

use WP_Irving\Component;

/**
 * Post components.
 *
 * @param  array    $response Endpoint response.
 * @param  WP_Query $query    Endpoint query.
 * @param  string   $context  Endpoint context.
 * @return array Endpoint response.
 */
function homepage_components( $response, $query, $context, $path ) {
	if ( $path === '/' || $path === '' ) {
		$response = [
			Component\admin_bar(),
			Component\post_wrapper(
				[
					'children' => [
						Component\content_grid(
							null,
							[
								'title' => __( 'Content Grid', 'irving-dev' ),
							]
						)->set_children_by_post_ids( $query->posts ),
					],
				]
			),
		];
	}
	return $response;
}
add_filter( 'wp_irving_components_route', __NAMESPACE__ . '\homepage_components', 10, 4 );
```