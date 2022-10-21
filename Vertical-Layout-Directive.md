Add to ngt-group to vertically position child controls based on their height.  This avoids the need to use absolute positioning.

During layout, each visible child's y position is calculated and updated.

Layout listens for `HEIGHT_CHANGED_EVENT` events.  All ng3-flat-ui that can change height dispatch this event when their height changes.

```ts
  set height(newvalue: number) {
    this._height = newvalue;
    if (this.mesh) {
      this.mesh.dispatchEvent({ type: HEIGHT_CHANGED_EVENT });
    }
  }
```

Vertical layout adds `HEIGHT_CHANGED_EVENT` event listeners for any new controls added to the group.

Vertical layout checks if updates are needed 60 times a second.

[vertical layout code](https://github.com/IRobot1/ng3-vr-examples/blob/master/projects/ng3-flat-ui/src/lib/vertical-layout.directive.ts)