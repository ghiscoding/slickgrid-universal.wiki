##### index
- [Create Item](/ghiscoding/slickgrid-universal/wiki/Composite-Editor-Modal#create-new-item)
- [Clone Item](/ghiscoding/slickgrid-universal/wiki/Composite-Editor-Modal#clone-item)

### Introduction
The Composite Editor Modal allows you to (create, clone, edit, mass update & mass selection changes). I believe the SlickGrid author names it as Composite Editor because it loops through each editor of all the column definitions and displays them in one composed form, hence the name Composite Editors. Also note that each editor are pulled directly from the column definition itself (their column title as well), so for example if you use `Editors.longText` then you will have a text area input associated to that field with the appropriate input label.

### Create New Item
You can Create a new row/item via the composite editor modal window, it will display all editors as blank input field. Also note that this feature requires the `enableAddRow` grid option to be enabled or else it will throw an error. 

##### with TypeScript
```ts
import { Column, CompositeEditorModalType } from '@slickgrid-universal/common';
import { SlickCompositeEditorComponent } from '@slickgrid-universal/composite-editor-component';

example class MyCompositeDemo {
  compositeEditorInstance: SlickCompositeEditorComponent;

  constructor() {
    this.compositeEditorInstance = new SlickCompositeEditorComponent();
  }

  prepareGrid() {
     this.columnDefinitions = [ /*...*/ ];

     this.gridOptions = {
       enableAddRow: true,           // required for Create/Clone
       enableCellNavigation: true,
       autoEdit: true,
       autoCommitEdit: true,
       enableCompositeEditor: true,
       registerExternalResources: [new ExcelExportService(), this.compositeEditorInstance],
    };
  }  

  openCompositeModal(modalType: CompositeEditorModalType = 'create') {
      // you can use a switch/case when using the Composite Modal for more than 1 modal type
      const modalTitle = 'Create Item';

      this.compositeEditorInstance?.openDetails({
        headerTitle: modalTitle,
        modalType,
        onError: (error) => alert(error.message), // you should define how to deal with error coming from the modal

        // you can optionally provide an async callback method when dealing with a backend server
        onSave: (formValues, _selection, dataContext) => {
          // simulate a backend server call which returns true (successful) after 30sec
          return new Promise(resolve => setTimeout(() => resolve(true), 500));
      });
  }
}
```

##### with ES6 for Salesforce code
```ts
example class MyCompositeDemo {
  compositeEditorInstance;

  prepareGrid() {
     this.columnDefinitions = [ /*...*/ ];

     this.gridOptions = {
       useSalesforceDefaultGridOptions: true,
       enableAddRow: true,           // only for Create/Clone
       enableCellNavigation: true,
       enableCompositeEditor: true,
    };
  }  

  openCompositeModal(modalType: CompositeEditorModalType = 'create') {
      // you can use a switch/case when using the Composite Modal for more than 1 modal type
      const modalTitle = 'Create Item';

      this.compositeEditorInstance.openDetails({
        headerTitle: modalTitle,
        modalType,
        onError: (error) => alert(error.message), // you should define how to deal with error coming from the modal

        // you can optionally provide an async callback method when dealing with a backend server
        onSave: (formValues, _selection, dataContext) => {
          // simulate a backend server call which returns true (successful) after 30sec
          return new Promise(resolve => setTimeout(() => resolve(true), 500));
      });
  }
}
```

### Clone Item
You can Clone an existing row/item via the composite editor modal window (basically allows you to copy a row but also to make edits before cloning it). The setup is nearly identical to the Create Item, just make sure to display appropriate modal title. Also note that this feature requires the `enableAddRow` grid option to be enabled or else it will throw an error. 

Refer to the [Create Item](/ghiscoding/slickgrid-universal/wiki/Composite-Editor-Modal#create-new-item) section for code sample

Just a side note on the UI, a good way to use this composite editor feature is probably with a Cell Menu (aka action menu)

![image](https://user-images.githubusercontent.com/643976/106016610-a03dec00-608d-11eb-80bd-1f6e0a404eb5.png)


### Edit Item
You can Edit an existing row/item via the composite editor modal window. The setup is nearly identical to the Create Item, just make sure to display appropriate modal title. 

Refer to the [Create Item](/ghiscoding/slickgrid-universal/wiki/Composite-Editor-Modal#create-new-item) section for code sample

Similar to the Clone Item, a good way to use this composite editor feature is probably with a Cell Menu (aka action menu)

### Mass Update
Mass Update allows you to apply changes (from the modal form) to the entire dataset, internally it will apply the changes to all the items in the grid via the DataView. However, you could also choose to refresh the grid yourself after calling the backend and if you choose to do that then you'll want to do that via the `onSave` async callback (once backend is done, refresh the grid). 

Note however that there is a subtle difference compare to the Create Item action, you need to specifically tag which column will show up in the Mass Update and you need to do that by adding `massUpdate: true` flag inside the `editor` property of each column definition that you wish to be included in the form.

##### with TypeScript
```ts
import { Column, CompositeEditorModalType } from '@slickgrid-universal/common';
import { SlickCompositeEditorComponent } from '@slickgrid-universal/composite-editor-component';

example class MyCompositeDemo {
  compositeEditorInstance: SlickCompositeEditorComponent;

  constructor() {
    this.compositeEditorInstance = new SlickCompositeEditorComponent();
  }

  prepareGrid() {
    this.columnDefinitions = [
      {
        id: 'percentComplete', name: '% Complete', field: 'percentComplete', 
        type: FieldType.number, sortable: true, filterable: true, 
        filter: { model: Filters.compoundSlider, operator: '>=' },
        editor: {
          model: Editors.slider,
          massUpdate: true,           // <-- this flag is required for Mass Update
          minValue: 0, maxValue: 100,
        },
      },
    ];

     this.gridOptions = {
       enableCellNavigation: true,
       autoEdit: true,
       autoCommitEdit: true,
       enableCompositeEditor: true,
       registerExternalResources: [new ExcelExportService(), this.compositeEditorInstance],
    };
  }  

  openCompositeModal(modalType: CompositeEditorModalType = 'mass-update') {
      // you can use a switch/case when using the Composite Modal for more than 1 modal type
      const modalTitle = 'Mass Update';

      this.compositeEditorInstance?.openDetails({
        headerTitle: modalTitle,
        modalType,
        onError: (error) => alert(error.message), // you should define how to deal with error coming from the modal

        // you can optionally provide an async callback method when dealing with a backend server
        onSave: (formValues, _selection, dataContext) => {
          // simulate a backend server call which returns true (successful) after 30sec
          return new Promise(resolve => setTimeout(() => resolve(true), 500));
      });
  }
}
```

##### with ES6 for Salesforce code
```ts
example class MyCompositeDemo {
  compositeEditorInstance;

  prepareGrid() {
     this.columnDefinitions = [ /*...*/ ];

     this.gridOptions = {
       useSalesforceDefaultGridOptions: true,
       enableAddRow: true,           // only for Create/Clone
       enableCellNavigation: true,
       enableCompositeEditor: true,
    };
  }  

  openCompositeModal(modalType: CompositeEditorModalType = 'create') {
      // you can use a switch/case when using the Composite Modal for more than 1 modal type
      const modalTitle = 'Mass Update All Records';

      this.compositeEditorInstance.openDetails({
        headerTitle: modalTitle,
        modalType,
        onError: (error) => alert(error.message), // you should define how to deal with error coming from the modal

        // you can optionally provide an async callback method when dealing with a backend server
        onSave: (formValues, _selection, dataContext) => {
          // simulate a backend server call which returns true (successful) after 30sec
          return new Promise(resolve => setTimeout(() => resolve(true), 500));
      });
  }
}
```