Irving can return different data from the same route using contexts. A context is additional information about the request that Irving will use to modify the data returned.

Supported contexts are
* `site` - Used to return global components, such as the header and footer.
* `pagination` - Used for only returning paginated results.