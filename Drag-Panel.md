Draggable window panel.  Panel can be expanded, collapsed, resized and closed.

![image](https://user-images.githubusercontent.com/25032599/197241122-5ed6dd36-fa47-476c-828b-245eac3f6f6f.png)

[drag-panel code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/drag-panel)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| title | string | blank | Panel title |
| titlefontsize | number | 0.07 | Size of title font |
| overflow | number | 16 | Number of characters to display before text is truncated |
| width | number | 1 | Width of panel in meters | 
| height | number | 1 | Height of panel in meters |
| minscale | number | 0.5 | The minimum scale allowed for the window |
| locked | boolean | false | When true, dragging is disabled.  When false, dragging is allowed |
| showexpand | boolean | true | When true, button to expand and collapse is visible.  When false, button is not visible |
| showclose | boolean | true | When true, close button is visible.  When false, close button is not visible and close is now allowed |
| resizable | boolean | true | When true, resizing the window is allowed.  When false, resizing is now allowed |
| expanded | boolean | true | When true, panel is visible.  When false, panel is not visible | 
| panelcolor | string | Theme panel color (black) | Panel background color.  Set to override theme color |
| hovercolor | string | Theme hover color (blue) | Color when interaction over title area.  Set to override theme color |
| labelcolor | string | Theme label color (white) | Title text color.  Set to override theme color |
| selectable | InteractiveObjects | undefined | Add to list of objects ray caster can test for overlap |

## Outputs
| Name | Type | Description |
| -- | -- | -- |
| close | boolean | Triggered when close button selected. Event value is always true

## Examples
```html

<flat-ui-drag-panel *ngIf="showimage" [title]="'Image Panel'" [showexpand]="false" [locked]="true" 
               [resizable]="false" [width]="2" [height]="1.5" [panelcolor]="panelcolor"
               [position]="[1.6, 1, -2.001]" [rotation]="[0, -30 | radian, 0]" [selectable]="selectable" 
               (close)="showimage=false">
  <ng-template let-parent="parent">
    <ngt-group [appendTo]="parent" [position]="[0, 0, 0.002]">
      <ngt-mesh>
        <ngt-plane-geometry [args]="[1.95, 1.45]"></ngt-plane-geometry>
        <ngt-mesh-standard-material [map]="texture"></ngt-mesh-standard-material>
      </ngt-mesh>
    </ngt-group>
  </ng-template>
</flat-ui-drag-panel>

```
