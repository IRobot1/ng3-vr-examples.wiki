Interact to pick color and shade.

![image](https://user-images.githubusercontent.com/25032599/197224220-9f91786e-2526-4c44-b5c0-0e2d5160c538.png)

[color-picker code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/color-picker)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| colorvalue | string | #ff0000 | #rrggbb text color |
| popupcolor | string | Theme popup color (gray) | Popup panel background color.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| colorpicked | text | Triggered when color value changed |
| close | boolean | Triggered when interaction outside of picker.  Event value is always true |

## Examples
```html

<flat-ui-color-picker *ngIf="input.showpicker" [colorvalue]="input.method.text"
                      [position]="input.position" [rotation]="input.rotation" [scale]="scale" [selectable]="selectable"
                      (colorpicked)="input.method.text = $event" (close)="input.showpicker=false;input.closeinput()">
</flat-ui-color-picker>

```
