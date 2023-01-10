Avatar image or initials displayed in circle

![image](https://user-images.githubusercontent.com/25032599/211632604-4ae1071d-b764-46f3-a014-c5ca10e4facf.png)

[Code](https://github.com/IRobot1/ng3-vr-examples/tree/master/projects/ng3-flat-ui/src/lib/avatar)

## Inputs
| Name | Type | Default | Description |
|--|--|--|--|
| radius | number | 0.06 | Radius of circle shape |
| url | string | blank | Optional. Texture URL of Avatar image  |
| initials | string | blank | Optional. Avatar initials to show in circle |
| iconcolor | string | #505050 | Theme button color. Color of circle when showing initials | 

## Outputs
None

## Examples
```html
<flat-ui-avatar [radius]="0.1" [initials]="'AN'" [iconcolor]="'orange'"  [position]="[0.1, 0.5, 0]">
</flat-ui-avatar>

<flat-ui-avatar [radius]="0.1" [url]="'assets/screenshots/dicebear.png'" [position]="[-0.1, 0.5, 0]">
</flat-ui-avatar>
```
