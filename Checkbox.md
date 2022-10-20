Basic checkbox

![image](https://user-images.githubusercontent.com/25032599/197074302-6d313b8e-6b02-42a0-80b0-038e79acb8a5.png)


[Code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/input-checkbox)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| checked | boolean | false | When true, checkbox is visible.  When true, checkbox is not visible |
| enabled | boolean | true | When true, box can be pressed.  When false, press and hover are disabled | 
| width | number | 0.1 | Width and height of checkbox in meters | 
| buttoncolor | string | Theme button color (#505050) | Button color when not active.  Set to override theme color |
| hovercolor | string | Theme hover color (blue) | Color when mouse or pointer over button.  Set to override theme color |
| truecolor | string | Theme true color (cornflowerblue) | Momentary color when mouse clicked, or pointer triggered.  Set to override theme color |
| iconcolor | string | Theme button icon color (white) | Color of button text.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own button geometry |
| material | Material | [MeshBasicMaterial](https://threejs.org/docs/#api/en/materials/MeshBasicMaterial) | Override to provide your own material |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| change | boolean | Triggered when check state changes. True when checked, false when unchecked |

## Examples
```html
<flat-ui-input-checkbox [position]="[0.4, 0, 0]" [checked]="checked" [selectable]="selectable" (change)="changed($event)">
</flat-ui-input-checkbox>

```
