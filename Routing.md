By default, WP Irving doesn't return any API data. You can hook into `wp_irving_components_route` to parse a route and return exactly what you need to render. We recommend writing your own routing.

# Example Routing

```php
<?php
/**
 * Routing.
 *
 * @package Project
 */

namespace Project;

/**
 * Execute components based on routing.
 *
 * @param array            $data     Data for response.
 * @param \WP_Query        $wp_query WP_Query object corresponding to this
 *                                   request.
 * @param string           $context  The context for this request.
 * @param string           $path     The path for this request.
 * @param \WP_REST_Request $request  WP_REST_Request object.
 * @return  array Data for response.
 */
function build_components_endpoint(
	array $data,
	\WP_Query $wp_query,
	string $context,
	string $path,
	\WP_REST_Request $request
) : array {

	// Build defaults.
	if ( 'site' === $context ) {
		$data['defaults'] = [
			( new \WP_Components\Head() )
				->set_query( $wp_query )
				->set_title( __( 'Default Site Name', 'project' ) ),
			( new Components\Header\Header() ),
			new \WP_Components\Body(),
			new Components\Footer\Footer(),
		];
	}

	// Begin building a head instance for this page.
	$head = new \WP_Components\Head();

	// Build template.
	switch ( true ) {

		/**
		 * Search results.
		 */
		case $wp_query->is_search():
			$template = ( new Components\Templates\Search() )->set_query( $wp_query );
			break;

		/**
		 * Homepage.
		 */
		case '/' === $path:
			$template = ( new Components\Templates\Homepage() )->set_post( $wp_query->post );
			break;

		/**
		 * Term archives.
		 */
		case $wp_query->is_tax():
		case $wp_query->is_category():
		case $wp_query->is_tag():
			$header->set_query( $wp_query );
			$template = ( new Components\Templates\Term_Archive() )->set_query( $wp_query );
			break;

		/**
		 * Posts.
		 */
		case $wp_query->is_single():
			$header->set_post( $wp_query->post );
			$template = ( new Components\Templates\Article() )->set_post( $wp_query->post );
			break;

		/**
		 * Pages.
		 */
		case $wp_query->is_page():
			$header->set_post( $wp_query->post );
			$template = ( new Components\Templates\Page() )->set_post( $wp_query->post );
			break;

		/**
		 * Error page.
		 */
		case $wp_query->is_404():
			// no break.
		default:
			$template = ( new Components\Templates\Error() )->set_query( $wp_query );
			break;
	}

	// Setup the page data based on routing.
	$data['page'] = $template->to_array()['children'];

	return $data;
}

add_filter( 'wp_irving_components_route', __NAMESPACE__ . '\build_components_endpoint', 10, 5 );
```