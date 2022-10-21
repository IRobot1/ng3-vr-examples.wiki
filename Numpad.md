Keypad for number input

![image](https://user-images.githubusercontent.com/25032599/197229091-00e5b211-3c8f-4887-af48-8c41ee3c0378.png)

[numpad code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/numpad)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| text | string | blank | Text value |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| popupcolor | string | Theme popup color (gray) | Keyboard panel background color.  Set to override theme color |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| pressed | boolean | Triggered when key button pressed |
| change | number | Triggered when text changed.  Event contains new text |
| close | boolean | Triggered when interaction outside of numpad. Event value is always true |

## Examples
```html

<flat-ui-numpad *ngIf="input.shownumpad" [text]="input.method.text"
                [position]="input.position" [rotation]="input.rotation" [scale]="scale" [selectable]="selectable"
                (change)="input.method.text = $event" (close)="input.shownumpad=false;input.closeinput()">
</flat-ui-numpad>


```