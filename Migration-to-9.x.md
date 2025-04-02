## Version 9 - ESM-only builds ⚡ (WIP)
This new release is focused around 2 things, we now ship ESM-only package (in other words, no more CJS) which should help decrease the build size a bit more. The other main change in this release is mainly internal, all project wrappers (Angular, Aurelia, React, Vue) were moved directly into Slickgrid-Universal, this will help tremendously with the maintenance (1 PR will run all for all wrappers at once, 1 click to publish new version, 1 codebase to troubleshoot for any wrapper, etc...).

Also note that we're skipping v6-8 and going straight to v9.0 and the reason is because some of the wrappers (Angular-Slickgrid, Aurelia-Slickgrid) were already at v8.x and so the next available major version bump is v9.0

#### Major Changes - Quick Summary
- minimum requirements bump
  - Node v20.0+
  - upgrade Vanilla-Calendar-Pro to v3 with flat config
  - simplified grid inputs (`columnDefinitions` => `columns`, `gridOptions` => `options`)
- skipping v6-8 and going straight to v9.0

> **Note:** if you come from an earlier version, please make sure to follow each migrations in their respected order (review previous migration guides)

## Changes

## Column Functionalities

### Date Editor/Filter
Vanilla-Calendar-Pro was upgraded to v3.0 and the main breaking change is that they migrated to flat config (instead of complex object config) and this mean that if you use any of their option, then you'll have to update them to be flat.

The biggest change that you will most probably have to update is the min/max date setting when using the `'today'` shortcut as shown below:

```diff
import { type VanillaCalendarOption } from '@slickgrid-universal/common';

prepareGrid() {
  this.columnDefinitions = [{
    id: 'finish', field: 'finish', name: 'Finish',
    editor: {
      model: Editors.date,
-      editorOptions: { range: { min: 'today' } } as VanillaCalendarOption,
+      editorOptions: { displayDateMin: 'today' } as VanillaCalendarOption,
    }
  }];
}
```

> [!NOTE]
> for a complete list of option changes, visit the Vanilla-Calendar-Pro [migration](https://github.com/uvarov-frontend/vanilla-calendar-pro/wiki/%5BMigration-from-v2.*.*%5D-New-API-for-all-options-and-actions-in-v3.0.0) page, which details every single options with their new option names.

## Grid Functionalities

