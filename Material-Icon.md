Show icon using [Google Material Icons](https://fonts.google.com/icons)

![image](https://user-images.githubusercontent.com/25032599/211670340-57e36ebf-9e80-40bb-9d27-8002f58942c4.png)

[Code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/material-icon)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| text | string | blank | Icon name |
| fontsize | number | 0.07 | Size of text within button |
| labelmaterial | Material | Theme label material (color white) | Material used for icon.  Set to override with custom material |

## Outputs
None

## Examples
```html
<flat-ui-material-icon [text]="'search'" [position]="[-0.1, 0.5, 0]"></flat-ui-material-icon>
<flat-ui-material-icon [text]="'home'" [position]="[0, 0.5, 0]"></flat-ui-material-icon>
<flat-ui-material-icon [text]="'menu'" [position]="[0.1, 0.5, 0]"></flat-ui-material-icon>
```
