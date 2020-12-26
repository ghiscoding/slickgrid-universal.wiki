##### updated for version `3.x`

##### index
- [Global Options](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#global-autoresize-options)
- [Delay a Grid Resize](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#delay-a-grid-resize)
- [Last Resize Dimension](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#last-resize-dimensions)
- [Pause Resizer](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#pause-the-resizer-when-auto-resize-is-enabled)
- [Add Grid Min/Max Height/Width](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#add-grid-minmax-heightwidth)
- [Add some Padding to the Calculation](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#add-some-padding-to-the-calculation)
- [Calculate Size by Container or Window Element](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#calculate-size-by-container-or-window-element)
- [Resize Grid with Fixed Dimensions](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#resize-the-grid-with-fixed-dimensions)
- [Troubleshooting](/ghiscoding/aurelia-slickgrid/wiki/Grid-Auto-Resize#troubleshooting)

### Description
Almost all grids from the demos are using the auto-resize feature, and the feature does what its name suggest, it resizes the grid to fill entirely within the container it is contained. It also automatically resizes when the user changes its browser size. 

### Demo
[Demo Page](https://ghiscoding.github.io/aurelia-slickgrid/#/slickgrid/example2) / [Demo ViewModel](/ghiscoding/aurelia-slickgrid/blob/master/src/examples/slickgrid/example2.ts)

### Usage
All you need to do is enable the Grid Option `enableAutoResize: true` and provide necessary information in the `autoResize`, at minimum you should provide your container name. 
##### View
```html
<div id="demo-container">
    <aurelia-slickgrid 
        grid-id="gridId" 
        column-definitions.bind="columnDefinitions" 
        grid-options.bind="gridOptions" 
        dataset.bind="dataset"
    </aurelia-slickgrid>
</div>
```

```ts
this.columnDefinitions = [
  // ... 
];

this.gridOptions = {
  autoResize: {
    containerId: 'demo-container'
  },
  enableAutoResize: true
};
```

#### AutoResize Options
There are multiple options you can pass to the `autoResize` in the Grid Options, you can see them all in the [autoResizeOption.interface](/ghiscoding/aurelia-slickgrid/blob/master/src/aurelia-slickgrid/models/autoResizeOption.interface.ts)

### Global `autoResize` options
If you always use the same configuration over and over (for example your container is always the same name), then I suggest you to look at the [Global Options](/ghiscoding/aurelia-slickgrid/wiki/Global-Options). This is the recommended way of using the auto-resize. 

### Delay a Grid Resize
Note that you can also delay the resize via the 1st argument to the `resizeGrid()` call.
```ts
  openSidebar() {
    this.isSidebarOpen = true;
    const delay = 100; // delay in milliseconds
    this.aureliaGrid.resizerService.resizeGrid(delay);
  }
```

### Last Resize Dimensions
The `resizeGrid()` returns a promise with the last used resize dimensions, that might be helpful to resize and fix another grid or DOM element height/width. For example, we use that in our project to resize a sidebar element to become the same height as the main grid.
```ts
async openSidebar() {
  this.isSidebarOpen = true;

  // resize the CPA list grid and resize the sidebar to the same height as the grid with it's pagination
  const lastDimensions = await this.aureliaGrid.resizerService.resizeGrid();
  if (lastDimensions && lastDimensions.heightWithPagination) {
    this.sidebarMaxHeight = `${lastDimensions.heightWithPagination}px`;
  }
}
```
### Pause the resizer (when auto-resize is enabled)
User can pause the resizer at any time and later resume the auto-resize. This might be useful in some use case, for example if you don't want the grid to resize after a certain event, you can pause the resizer before the action. 

##### View
```html
  <button class="btn btn-default btn-sm"
    click.delegate="togglePauseResizer()">
    Pause auto-resize: <b>${resizerPaused}</b>
  </button>

    <aurelia-slickgrid 
        grid-id="gridId" 
        column-definitions.bind="columnDefinitions" 
        grid-options.bind="gridOptions" 
        dataset.bind="dataset"
        on-aurelia-grid-created.delegate="aureliaGridReady($event.detail)"
    </aurelia-slickgrid>
```

##### Component
```ts
export class MyComponent {
  aureliaGrid: AureliaGridInstance;
  resizerPaused = false;

  aureliaGridReady(aureliaGrid: AureliaGridInstance) {
    this.aureliaGrid = aureliaGrid;
  }

  togglePauseResizer() {
    this.resizerPaused = !this.resizerPaused;
    this.aureliaGrid.resizerService.pauseResizer(this.resizerPaused);
  }
}
```

### Add Grid Min/Max Height/Width 
You can set some values for minimum, maximum grid height and width that will be analyzed while executing the calculate available space for the grid.

```ts
this.gridOptions = {
  enableAutoResize: true,
  autoResize: {
    maxHeight: 600,
    minHeight: 250,
    maxWidth: 800,
    minWidth: 200;
  }
}
```

### Add some Padding to the Calculation
Sometime the resizer is very close to the perfect size but you can just want to remove a bit more pixels for the total calculation, you can do that by simply adding paddings as shown below

```ts
this.gridOptions = {
  enableAutoResize: true,
  autoResize: {
    rightPadding: 20,  // note that there's no left option since we don't control the grid position
    bottomPadding: 25, // a good example of this usage is when the user adds Pagination, it adds a bottomPadding of about 30px 
  }
}
```

### Calculate Size by Container or Window Element
The default way of calculating the available size is by the window element but in some rare case you might need to calculate by the container element.
So if you do want to calculate the size by the container, then you can write it as shown below (for more info, see Angular-Slickgrid issue [#175](https://github.com/ghiscoding/Angular-Slickgrid/issues/175))

```ts
this.gridOptions = {
  enableAutoResize: true,
  autoResize: {
    calculateAvailableSizeBy: 'container'  // the 2 options would be 'container' | 'window'
  }
}
```

### Resize the Grid with fixed Dimensions
You can call `resizeGrid()` method at any point in time by passing dimensions as the 2nd argument of that method, that would in terms bypass the auto-resize (if enabled that is). 

##### Component
```ts
export class MyComponent {
  aureliaGrid: AureliaGridInstance;

  aureliaGridReady(aureliaGrid: AureliaGridInstance) {
    this.aureliaGrid = aureliaGrid;
  }

  togglePauseResizer() {
    const delay = 0;
    this.aureliaGrid.resizerService.gridResize(delay, { height: 800: width: 600 });
  }
}
```

## Troubleshooting
### Why is my grid not resizing?
1. Have you put your grid in a `<div>` container referenced in your `autoResize` grid options?
2. I have the container defined but it still doesn't resize, why?

#### Possible reason 1
This feature uses `window.resize` event and if you change the size of your DIV programmatically, it will **not** change the size of your grid, mainly because that action did not trigger a `window.resize` event. However to circumvent this issue, you can call the auto-resize of the grid manually with the `ResizerService`. For example, we change the DIV CSS classes to use a different Bootstrap container size, that won't trigger an event and we have to manually call the resize, below is the code to do that.

```ts
  closeSidebar() {
    this.isSidebarOpen = false;
    this.sgb.resizerService.resizeGrid();
  }

  openSidebar() {
    this.isSidebarOpen = true;
    this.sgb.resizerService.resizeGrid();
  }
```

#### Possible reason 2
The resizer is **not perfect** and the DOM elements might not always show the correct height/width, in some cases certain `<div>` could show in the UI but return a height of `0px` and that will throw off the resizer. If that is your problem then search for the `clearfix` hack, this css trick [article](https://css-tricks.com/snippets/css/clear-fix/) might help you with that. In some other cases, you might just need to add some extra padding, that is why the resizer has the 2 properties built for that, `rightPadding` and `bottomPadding` that can be provided to the `autoResize` grid option.