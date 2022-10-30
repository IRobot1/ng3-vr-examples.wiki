Select value from a range

![image](https://user-images.githubusercontent.com/25032599/197077900-e5f5df99-a8b1-4bac-8f88-b4f60467fc60.png)

[input-slider code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/input-slider)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| value | number | 0 | Current value within range |
| min | number | 0 | Minimum value in range |
| max | number | 10 | Maximum value in range |
| step | number | 1 | Amount value increments when sliding. Default is 10% of max-min |
| width | number | 1 | Width of slider in meters | 
| height | number | 0.1 | Height of slider in meters |
| enabled | boolean | true | When true, slider can be moved.  When false, interaction is disabled | 
| backgroundmaterial | Material | Theme button material (color #505050) | Background material.  Set to override with custom material |
| disabledmaterial | Material | Theme disabled material (color #666666) | Disabled material.  Set to override with custom material |
| outlinematerial | LineBasicMaterial | Theme outline material (color white) | Outline material.  Set to override with custom material |
| slidermaterial | Material | Theme slider material (color yellow) | Checkbox material.  Set to override with custom material |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |
| geometry | BufferGeoemtry | Rounded rectangle shape | Override to provide your own geometry |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| change | number | Triggered when value changed. Event contains new value |

## Examples
```html
<flat-ui-input-slider [visible]="item._min && item._max" [width]="0.5" [min]="item._min" [max]="item._max"
                      [step]="item._step" [value]="numbervalue" [selectable]="selectable" [enabled]="item.enabled"
                      (change)="numbervalue=$event">
</flat-ui-input-slider>
```
