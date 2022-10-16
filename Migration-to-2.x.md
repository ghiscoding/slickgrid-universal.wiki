## Bye Bye jQueryUI... welcome [SortableJS](https://sortablejs.github.io/Sortable/)
## Bye Bye jQueryUI... welcome [SortableJS](https://sortablejs.github.io/Sortable/)

**NOTE:** if you come from an earlier version, it is very important that you follow the migrations in order

#### Major Changes - Quick Summary
- upgrade `aurelia-i18n` to major version `>=4.0.0`
- replaced jQueryUI with [SortableJS](https://sortablejs.github.io/Sortable/)
  - follow changes to [Kraaden Autocomplete](#replace-jqueryui-autocomplete-with-kraaden-autocomplete)

---

### Removed Code
Since we removed jQueryUI and we were using jQueryUI Slider for the `Filters.SliderRange`, we had to remove the Slider Range since we don't have a replacement at the moment, though it might come in the future.

### @deprecated Code
##### Text Export Service
- `exportOptions` was renamed to `textExportOptions`
- `enableExport` was renamed to `enableTextExport`

##### SASS - Autocomplete 
Since we replaced the jQueryUI Autocomplete with [Kraaden Autocomplete](https://github.com/kraaden/autocomplete) (see below) and for that reason we removed a few unnecessary SASS/CSS variables that are no longer necessary and were removed.

###### variables removed
- `$slick-autocomplete-box-shadow`
- `$slick-autocomplete-border-radius`
- `$slick-autocomplete-hover-color`
- `$slick-autocomplete-hover-border-color`
- `$slick-autocomplete-loading-input-bg-color`
- `$slick-autocomplete-min-width`
- `$slick-autocomplete-overflow-x`
- `$slick-autocomplete-overflow-y`
- `$slick-autocomplete-text-color`
- `$slick-autocomplete-text-overflow`
- `$slick-autocomplete-text-padding`

## Changes

### Text Export Service

Here's an example of the code change that you need to do
```diff
this.gridOptions = {
- enableExport: true,
- exportOptions: {
+ enableTextExport: true,
+ textExportOptions: {
    sanitizeDataExport: true
  },
```

### Replaced JqueryUI Autocomplete with [Kraaden Autocomplete](https://github.com/kraaden/autocomplete)
Since we removed and no longer use jQueryUI, we had to replace the AutoComplete Editor/Filter with another library and we settled on the 3rd party lib [Kraaden Autocomplete](https://github.com/kraaden/autocomplete) which does everything that the jQueryUI one was doing. There are subtle changes which only requires couple line of changes.

You will notice that the `model` change is nearly the same, there are 2 chars that are different (a lower `c` and a `r` at the end forms the new word `autocompleter`)

If you were using the Autocomplete `onSelect` callback, it got renamed to `onSelectItem`. If you were using `openSearchListOnFocus`, then that is now simply `showOnFocus` with the Kraaden Autocomplete (refer to Kraaden Autocomplete [options](https://github.com/kraaden/autocomplete#options), to use them in `editorOptions` or `filterOptions`)

```diff
import {
-  AutocompleteOption,
+  AutocompleterOption,
} from '@slickgrid-universal/common';

prepareGrid() {
  this.columnDefinitions = [{
    id: 'cityOfOrigin', name: 'City of Origin', field: 'cityOfOrigin',
    filterable: true,
    editor: {
-     model: Editors.autoComplete,
+     model: Editors.autocompleter,
      editorOptions: {
        minLength: 3,
        forceUserInput: true,
-       source: (request, response) => {
+       fetch: (searchText, updateCallback) => {
          $.ajax({
            url: 'http://gd.geobytes.com/AutoCompleteCity',
            dataType: 'jsonp',
            data: {
-             q: request.term
+             q: searchText
            },
            success: (data) => {
-             response(data);
+             updateCallback(data);
            }
          });
        }
-     } as AutocompleteOption,
+     } as AutocompleterOption,
    filter: {
-     model: Filters.autoComplete,
+     model: Filters.autocompleter,
      filterOptions: {
        // ... the rest is the same as the Editor
      }
    }
  }
}
```