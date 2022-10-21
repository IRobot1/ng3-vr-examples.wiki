Expand and collapse panel containing other controls.  Use ng-template to define content of container panel.

![image](https://user-images.githubusercontent.com/25032599/197240852-dff17ea2-f1d4-4b33-9bee-e560873e930d.png)

[expansion-panel code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/expansion-panel)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| title | string | blank | Panel title |
| overflow | number | 24 | Number of characters to display before text is truncated |
| width | number | 1 | Width of panel in meters | 
| height | number | 1 | Height of panel in meters |
| titleheight | number | 0.1 | Height of title area |
| expanded | boolean | true | When true, panel is visible.  When false, panel is not visible | 
| panelcolor | string | Theme panel color (black) | Panel background color.  Set to override theme color |
| labelcolor | string | Theme label color (blue) | Title text color.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |

## Outputs
None

## Examples
```html

<flat-ui-expansion-panel [selectable]="selectable" [title]="gui.title" [width]="gui.width" [height]="gui.height" [expanded]="gui.expanded" 
       [position]="position" [rotation]="rotation" [scale]="scale">
  <ng-template let-parent="parent">

     <flat-ui-label [text]="'icon button'" [width]="0.6"></flat-ui-label>

  </ng-template>
</flat-ui-expansion-panel>


```
