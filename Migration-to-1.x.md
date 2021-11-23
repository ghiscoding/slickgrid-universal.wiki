### @deprecated Code (removed)
- removed `columns` from Column Picker option, use `visibleColumns` instead.
- removed `columns` from Grid Menu option, use `visibleColumns` instead.
- removed `findItemInHierarchicalStructure()` method, use `findItemInTreeStructure` instead.

## Changes

### SlickGrid Controls/Plugins (Extensions)
Since all SlickGrid controls/plugins were rewritten and moved into Slickgrid-Universal (prior to the new release, we were using them from SlickGrid repo and we had Extension bridges in Slickgrid-Universal but now all the code exist in Slickgrid-Universal), they were also rewritten as plain vanilla JS (basically there's no more jQuery code with exception of Draggable Grouping which still require jQueryUI).

Because of all the rewriting, it makes sense to rename the method `getSlickgridAddonInstance` to `getExtensionInstanceByName` and it now return the instance directly and it also automatically infers the correct return instance class as well.

Here's an example of the code change that you need to do
```diff
 toggleGridMenu(e: Event) {
    if (this.sgb?.extensionService) {
-     const gridMenuInstance = this.sgb.extensionService.getSlickgridAddonInstance(ExtensionName.gridMenu); // return type was `any`
+     const gridMenuInstance = this.sgb.extensionService.getExtensionInstanceByName(ExtensionName.gridMenu); // return type now infers `SlickGridMenu` instance
      gridMenuInstance.showGridMenu(e);
    }
  }

```