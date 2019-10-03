The forms API exists to handle form data. You can register a new form endpoint via the `wp_irving_form_endpoints` filter. You must provide a slug and callback method. Here's an example:
```php
add_filter(
	'wp_irving_form_endpoints',
	function( $endpoints ) {
		$endpoints[] = [
			'slug'     => 'contact_form',
			'callback' => 'get_contact_form_response',
		];
		return $endpoints;
	}
);
```