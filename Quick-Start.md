This is the companion doc to [Irving's Quick Start guide](https://github.com/alleyinteractive/irving/wiki/Quick-Start).

## Install and activate the plugin
😃 

## Update your home URL
Change your site's `home` option to point to your Irving application.
`wp option update home http://localhost:3001`

## Setup some hello world routing
The only remaining hard requirement is setting up your routing, utilizing the `wp_irving_components_route` filter.

If you want to just quickly see something on the page, you can print the WP_Query to the frontend by adding this line in your theme:
`add_filter( 'wp_irving_wp_query_debug', '__return_true' );`

Or if you're ready to dive in and set up custom routing, here's an example to get you started. It will render the content if you go to a WordPress post on the Irving frontend, or a 404 message for all other URLs.
```php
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
): array {

	// Build a default head and body.
	if ( 'site' === $context ) {
		$data['defaults'] = [
			[
				'name'     => 'head',
				'config'   => [],
				'children' => [
					[
						'name' => 'title',
						'config' => [],
						'children' => [
							get_bloginfo( 'name' ),
						]
					]
				],
			],
			[
				'name'     => 'body',
				'config'   => [],
				'children' => [],
			],
		];
	}

	// Build page.
	switch ( true ) {

		/**
		 * Single.
		 */
		case $wp_query->is_single():
			$data['page'][] = [
				'name'     => 'body',
				'config'   => [],
				'children' => [
					[
						'name' => 'html',
						'config' => [
							'content' => get_the_title( $wp_query->post->ID ),
						],
						'children' => [],
					],
					[
						'name' => 'image',
						'config' => [
							'src' => 'https://place-hold.it/300x300/666666/000000.jpg',
						],
						'children' => [],
					],
					[
						'name' => 'html',
						'config' => [
							'content' => $wp_query->post->post_content,
						],
						'children' => [],
					]
				],
			];
			break;

		/**
		 * Error page.
		 */
		case $wp_query->is_404():
		default:
			$data['page'][] = [
				'name'     => 'body',
				'config'   => [],
				'children' => [
					[
						'name' => 'html',
						'config' => [
							'content' => __( 'Sorry, but we could not find the page you\'re looking for!', 'my-site' ),
						],
						'children' => [],
					]
				],
			];
			break;
	}

	return $data;
}
add_filter( 'wp_irving_components_route', __NAMESPACE__ . '\build_components_endpoint', 10, 5 );
```

## Step up your game
While you don't need to use [WP Components](https://github.com/alleyinteractive/wp-components), you can realize a lot of efficiency gains by doing so. Instead of building the JSON output from scratch, you can use existing components for common items. For example, in the code above, we could replace our placeholder image
```php
[
	'name' => 'image',
	'config' => [
		'src' => 'https://place-hold.it/300x300/666666/000000.jpg',
	],
	'children' => [],
],
```
with a fully-fleshed out featured image for the post
```php
( new \WP_Components\Image() )->set_post_id( $wp_query->post->ID  )->set_config_for_size( 'full' ),
```

Note, you'll also need to register your size (in `functions.php` or similar):
```php
\WP_Components\Image::register_sizes(
	[
		'full' => [
			'sources' => [],
		],
	]
);
```