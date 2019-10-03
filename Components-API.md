The components API is WP Irving's primary API. The [Irving Components API wiki](https://github.com/alleyinteractive/irving/wiki/Components-API) describes it in detail. Below is some additional information.

## Query params
Irving will pass a `path` param and a `context` param. `path` is equal to the path of the current page. `context` will be either `page` or `site` - `site` on initial load and `page` for all additional requests. Any extra params are also passed.

## Filtering the output
You should modify the data returned to the endpoint by using the `wp_irving_components_route` filter.

## Filtering the status code
You can modify the status code returned using the `wp_irving_components_route_status` filter.