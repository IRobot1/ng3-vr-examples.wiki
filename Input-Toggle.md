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
| width | number | 0.2 | Width of button in meters | 
| height | number | 0.1 | Height of button in meters |
| enabled | boolean | true | When true, toggle can be changed.  When false, interaction is disabled | 
| buttoncolor | string | Theme button color (#505050) | Input toggle background color.  Set to override theme color |
| hovercolor | string | Theme hover color (blue) | Color when interaction over button.  Set to override theme color |
| falsecolor| string | Theme false color (white) | Color when state is false.  Set to override theme color |
| truecolor| string | Theme true color (cornflowerblue) | Color when state is true.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own geometry |
| material | Material | [MeshBasicMaterial](https://threejs.org/docs/#api/en/materials/MeshBasicMaterial) | Override to provide your own material |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| change | boolean | Triggered when state changed.  Event contains new state |

## Examples
```html

<flat-ui-input-toggle [position]="[0.55, 0, 0]" [checked]="checked" [selectable]="selectable" (change)="changed($event)">
</flat-ui-input-toggle>

```
