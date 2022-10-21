Add to ngt-group to horizontally position child controls based on their width.  This avoids the need to use absolute positioning.

During layout, each visible child's x position is calculated and updated.

Layout listens for `WIDTH_CHANGED_EVENT` events.  All ng3-flat-ui dispatch this event when their width changes.

```ts
  set width(newvalue: number) {
    this._width = newvalue;
    if (this.mesh) {
      this.mesh.dispatchEvent({ type: WIDTH_CHANGED_EVENT });
    }
  }
```

Horizontal layout adds `WIDTH_CHANGED_EVENT` event listeners for any new controls added to the group.

Horizontal layout checks if updates are needed 60 times a second.

[horiztonal layout code](https://github.com/IRobot1/ng3-vr-examples/blob/master/projects/ng3-flat-ui/src/lib/horizontal-layout.directive.ts)