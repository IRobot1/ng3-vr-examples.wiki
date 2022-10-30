Toggle Boolean state. Interact to toggle state.

|| 
|--|
| ![image](https://user-images.githubusercontent.com/25032599/197213261-f6057450-c7eb-4222-b01d-ce7f28c8a9da.png) | 
|![image](https://user-images.githubusercontent.com/25032599/197213433-d4d6c6e7-f91d-4eba-8e74-b5cc4d009039.png) |


[input-toggle code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/input-toggle)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| checked | boolean| false | State of toggle position |
| enabled | boolean | true | When true, toggle can be changed.  When false, interaction is disabled | 
| width | number | 0.2 | Width of button in meters | 
| height | number | 0.1 | Height of button in meters |
| backgroundmaterial | Material | Theme button material (color #505050) | Background material.  Set to override with custom material |
| disabledmaterial | Material | Theme disabled material (color #666666) | Disabled material.  Set to override with custom material |
| outlinematerial | LineBasicMaterial | Theme outline material (color white) | Outline material.  Set to override with custom material |
| falsematerial | Material | Theme toggle false material (color white) | Toggle false material.  Set to override with custom material |
| truematerial | Material | Theme toggle true material (color cornflowerblue) | Toggle true material.  Set to override with custom material |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own geometry |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| change | boolean | Triggered when state changed.  Event contains new state |

## Examples
```html

<flat-ui-input-toggle [position]="[0.55, 0, 0]" [checked]="checked" [selectable]="selectable" (change)="changed($event)">
</flat-ui-input-toggle>

```
