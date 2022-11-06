Basic SVG icon.  Supports inline or loading from URL

![image](https://user-images.githubusercontent.com/25032599/200181999-3a1e5bb9-7cc3-44dd-8791-9b29cb8612c0.png)

[Code](https://github.com/IRobot1/ng3-vr-examples/blob/master/projects/ng3-flat-ui/src/lib/icon)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| url | string | URL | Link to SVG file containing icon |
| svg | string | blank | Inline SVG for icon |
| width | number | 0.1 | Width and height of icon in meters | 
| iconmaterial | Material | [MeshBasicMaterial](https://threejs.org/docs/#api/en/materials/MeshBasicMaterial) | Override to provide your own material |

## Outputs
None

## Examples
```html
<flat-ui-icon [svg]="svg"></flat-ui-icon>
<flat-ui-icon [url]="'assets/webgl.svg'" [iconmaterial]="iconmaterial.instance.value"></flat-ui-icon>
```
