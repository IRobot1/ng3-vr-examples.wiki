Basic clickable button with optional text

![image](https://user-images.githubusercontent.com/25032599/197074242-7ae02321-9d1e-449e-ac19-f7393662fa64.png)

[Code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/button)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| text | string | blank | Optional text to show in button |
| textjustify | number, left, center, right | center | Text justification relative to center of button |
| fontsize | number | 0.07 | Size of text within button |
| width | number | 0.5 | Width of button in meters | 
| height | number | 0.1 | Height of button in meters |
| active | boolean | false | When true, button displayed as pressed.  When false, not pressed |
| enabled | boolean | true | When true, button can be pressed.  When false, press and hover are disabled | 
| buttoncolor | string | Theme button color (#505050) | Button color when not active.  Set to override theme color |
| disabledcolor | string | Theme disabled color (#666666) | Button color when disabled.  Set to override theme color |
| hovercolor | string | Theme hover color (blue) | Color when mouse or pointer over button.  Set to override theme color |
| clickcolor | string | Theme click color (cornflowerblue) | Momentary color when mouse clicked, or pointer triggered.  Set to override theme color |
| labelcolor | string | Theme button label color (white) | Color of button text.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own button geometry |
| material | Material | [MeshBasicMaterial](https://threejs.org/docs/#api/en/materials/MeshBasicMaterial) | Override to provide your own material |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| pressed | boolean | Triggered when button clicked |

## Examples
```html
<flat-ui-button [text]="item.title" [width]="width-0.04" [selectable]="selectable" [enabled]="item.enabled"
                (pressed)="execute()">
</flat-ui-button>

<flat-ui-button [text]="'SIGN UP'" [labelcolor]="textcolor" [selectable]="selectable"
                [geometry]="buttongeometry" [material]="signupmaterial" [enabled]="isinputvalid"
                [buttoncolor]="signupcolor" [hovercolor]="hovercolor" [fontsize]="0.1"
                (pressed)="signupPressed()">
</flat-ui-button>
```
