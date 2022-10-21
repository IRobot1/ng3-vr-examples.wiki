Show text value. Interact to open keyboard to modify value.

![image](https://user-images.githubusercontent.com/25032599/197079541-9fe8daba-8ca9-47b6-bbda-2a9348fe9b2d.png)

[input-text code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/input-text)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| text | string | blank | Text value |
| overflow | number | 6 | Number of characters to display before text is scrolled |
| password | boolean | false | When true, each character is displayed with * |
| placeholder | text | undefined | Optional text to show when text is blank |
| width | number | 0.5 | Width of button in meters | 
| height | number | 0.1 | Height of button in meters |
| enabled | boolean | true | When true, button can be pressed.  When false, press and hover are disabled | 
| buttoncolor | string | Theme button color (#505050) | Input box background color.  Set to override theme color |
| hovercolor | string | Theme hover color (blue) | Color when interaction over button.  Set to override theme color |
| textcolor | string | Theme string color (lime) | Color of input text.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own geometry |
| material | Material | [MeshBasicMaterial](https://threejs.org/docs/#api/en/materials/MeshBasicMaterial) | Override to provide your own material |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| change | number | Triggered when text changed.  Event contains new text |
| openinput | Object3D | Triggered when interaction requested.  Event contains mesh showing text |

## Examples
```html

<flat-ui-input-text #keyboard [text]="textvalue" [overflow]="10" [selectable]="selectable" [enabled]="item.enabled"
                    (change)="textvalue=$event" (openinput)="input.openkeyboard($event, keyboard, textvalue)">
</flat-ui-input-text>

```
