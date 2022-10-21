Toggle state of a choice.  Interact to toggle state of choice.

![image](https://user-images.githubusercontent.com/25032599/197220971-ac2f55d1-c36f-49b1-bad7-fcbc8f2f0ea5.png)


[radio-button code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/radio-button)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| checked | boolean | false | When true, button is filled. When false, button is empty |
| segments | number | 32 | Roundness of button shape.  See [CircleGeometry](https://threejs.org/docs/index.html?q=circle#api/en/geometries/CircleGeometry)  |
| width | number | 0.1 | Width and height of button in meters | 
| enabled | boolean | true | When true, state can be changed.  When false, interaction is disabled | 
| buttoncolor | string | Theme button color (#505050) | Input box background color.  Set to override theme color |
| hovercolor | string | Theme hover color (blue) | Color when interaction over button.  Set to override theme color |
| truecolor | string | Theme true color (lime) | Color of input text.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own geometry |
| material | Material | [MeshBasicMaterial](https://threejs.org/docs/#api/en/materials/MeshBasicMaterial) | Override to provide your own material |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| change | number | Triggered when number changed.  Event contains new number |

## Examples
```html

<flat-ui-radio-button [checked]="checked" [selectable]="selectable" [enabled]="false" 
     [segments]="8" [rotation]="[0, 0, 22.5 |radian]" (change)="changed($event)">
</flat-ui-radio-button>


```
