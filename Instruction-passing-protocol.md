## Command definition

### Legend
- ___THIS___ level is the traffic direction (upstream or downstream)
  - __THIS__ level is the class type (canvas or component)
    - THIS level is the operation type (CREATE, INIT, UPDATE, etc)
      - `this` level defines each entry of the axillary data dictionary

### Protocol
- ___DOWNSTREAM COMMAND___
  - __CANVAS__
    - CREATE
      - `size`: width and height as a list of integers
  - __COMPONENT__
    - INIT
      - `loc`: x and y coordinates as a list of integers
      - `shape`: {`circle`, `rectangle`}
      - `texture`: color code (eg. `#cafebebe`), or image path as a string
      - `size`: if shape is rectangle, then width and height as a list. If shape is circle, then radius as an integer.
    - UPDATE
      - `action`: {`move`, `change_size`, `change_texture`}
      - `loc` (if action is "move"): new x and y coordinates as a list of integers
      - `factor` (if action is "change_size"): scaling factor for resizing
      - `texture` (if action is "change_texture"): color code (eg. `#cafebebe`), or image path as a string
- ___UPSTREAM RESPONSE___
  - __COMPONENT__
    - UPDATE
      - `action`: {`click`}

## Examples
### Downstream command
```JSON
{
    "class":     "CANVAS",
    "target":    "",
    "operation": "CREATE",
    "ax_data":   {
        "size": [800, 1200]
    }
}
```

```JSON
{
    "class":     "COMPONENT",
    "target":    "cat_0",
    "operation": "INIT",
    "ax_data":   {
        "loc":     [100, 100],
        "shape":   "circle",
        "texture": "cat_img-0.png",
        "size": [10, 10]
    }
}
```

```JSON
{
    "class":     "COMPONENT",
    "target":    "cat_0",
    "operation": "UPDATE",
    "ax_data":   {
        "action":      "change_texture",
        "new_texture": "ugly_cat.png"
    }
}
```

```JSON
{
    "class":     "COMPONENT",
    "target":    "cat_0",
    "operation": "update",
    "ax_data":   {
        "action":      "change_texture",
        "new_texture": "ugly_cat.png"
    }
}
```

### Upstream response
```JSON
{
    "class":     "COMPONENT",
    "target":    "cat_0",
    "operation": "UPDATE",
    "ax_data":   {
        "action": "click"
    }
}
```