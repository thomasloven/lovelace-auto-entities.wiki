Template filters gives you lots of extra power - especially when combined with [layout-card](https://github.com/thomasloven/lovelace-layout-card#use-with-entity-filters).

Eg:

```yaml
type: custom:auto-entities
card:
  type: custom:layout-card
  layout_type: masonry
  layout: {}
  cards: []
  view_layout: {}
filter:
  exclude: []
  include:
    - domain: light
      options:
        type: custom:auto-entities
        card:
          type: custom:layout-card
        filter:
          template: |
            {{ [
              {
                "type": "entities",
                "title": state_attr(config.entity, "friendly_name"),
                "entities": [config.entity]
              },
              {
                "type": "button",
                "entity": config.entity
              }
            ] }}
```
![image](https://user-images.githubusercontent.com/1299821/123875086-5fe2e280-d939-11eb-9e39-a2b521552f33.png)

