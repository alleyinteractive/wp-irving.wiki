* Take advantage of the `set_invalid()` function when you need to easily enable/disable a component from rendering.
* Try to keep the React components simple. When possible, handle string concatenation and string translations at the API level.
* Use the Image component for all images rather than passing the source URL as a config item.
* Only pass config values that the React components will need. This helps keep endpoints simple and clean.