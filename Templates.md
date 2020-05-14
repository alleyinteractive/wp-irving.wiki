# Overview
WP Irving comes with its own version of templates help build your Irving site. Using the same format a the [Components API](components-api), you can rapidly iterate and build templates.

`/your-theme/templates/single.json`
```json
{
  "page": [
    {
      "name": "irving/body-wrapper",
      "children": [
        {
          "name": "irving/heading",
          "config": {
            "tag": "h1"
          },
          "children": [
            { "name": "post/title" }
            {
              "name": "post/content",
              "config": {
                "themeName": "body"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

## Routing
WP Irving implements the same logic as the [WP Template Hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/). This allows developers to follow already documented and well understood conventions when writing a theme.

# Template Parsing
## Template Parts
## Data Provider
## Callbacks

# Components
## Structure
## Component Registry

## Component Class