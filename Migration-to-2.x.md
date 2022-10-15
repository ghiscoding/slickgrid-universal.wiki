### @deprecated Code
##### Text Export Service
- `exportOptions` was replaced by `textExportOptions`
- `enableExport` was renamed by `enableTextExport`

## Changes

#### Text Export Service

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

#### Replace JqueryUI Autocomplete with [Kraaden Autocomplete](https://github.com/kraaden/autocomplete)
Since we removed and no longer use jQueryUI, we had to replace the AutoComplete Editor/Filter with another library and we settled on the 3rd party lib [Kraaden Autocomplete](https://github.com/kraaden/autocomplete) which does everything that the jQueryUI one was doing. There are subtle changes which only requires couple line of changes.

You will notice that the `model` change is nearly the same, there are 2 chars that are different (a lower `c` and a `r` at the end forms the new word `autocompleter`)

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