WordPress previews do not work out of the box. Since previews are based on the templating system, and Irving works outside of that cycle, previews need some custom routing.

Previews in WordPress only support posts out of the box. This means that Irving can usually route previews using the [WP Irving routing](Routing) (just how you'd expect in a traditional WordPress templated site).

# Authenticated Previews
This hasn't been figured out yet, but should be simple after [Irving Core Authentication](https://github.com/alleyinteractive/irving/wiki/authentication) is sorted out.

## Non-Authenticated Previews
As a temporary stop-gap, you may decide to make previews public. We can modify the post status for content being previewed using this code,

```
// Enable public previews to circumvent a lack of authentication in Irving.
add_filter(
	'wp_irving_components_request',
	function ( $request ) {
		if (
			true === (bool) $request->get_param( 'preview' )
			|| 0 !== absint( $request->get_param( 'p' ) )
		) {
			// Make previews public.
			add_filter(
				'posts_results',
				function ( $posts ) {
					if ( empty( $posts ) ) {
						return $posts;
					}
					$posts[0]->post_status = 'publish';
					return $posts;
				}
			);
		}
	}
);

// Temporarily disable post preview nonces.
remove_action( 'init', '_show_post_preview' );
```

# Routing Previews
To ensure previews work without any custom code, stick to routing that respects the post type.