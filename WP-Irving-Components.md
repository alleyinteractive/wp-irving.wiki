# What is a component?
WP Irving ships with an Irving/Component class that developers can leverage to easily create, validate, and encapsulate components, using object oriented principals.

# Structure
An Irving component

```json
{
	"name": "component/name",
	"config": {},
	"children": []
}
```

# File and Folder Structure
* /component-name
  * /index.js
  * /index.php
  * /component.json
  * /themes/
    * /default.js