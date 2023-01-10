Image using Basic Material

![image](https://user-images.githubusercontent.com/25032599/211634028-ff6d7a9a-2dec-4e82-b0a0-02e67b56ed66.png)

Image supports hover and clicking like a button when enabled

[Code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/basic-image)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| map | string | blank | Optional. URL of texture to display |
| maptexture | Texture | blank | Optional. Already loaded texture to display |
| width | number | 1 | Width of image in meters | 
| height | number | 1 | Height of image in meters |
| enabled | boolean | false | When true, image can be pressed.  When false, press and hover are disabled | 
| outlinematerial | LineBasicMaterial | Theme outline material (color white) | Material used for button outline.  Set to override with custom material |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| pressed | void | Triggered when button clicked |

## Examples
```html
<flat-ui-basic-image [width]="1.95" [height]="1.45" [map]="image" [enabled]="true" [selectable]="selectable" (pressed)="nextimage()">
</flat-ui-basic-image>
```
