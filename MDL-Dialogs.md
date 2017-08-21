### Modal windows for dedicated user input.

The origin MDL documentation is available at [Dialogs](https://getmdl.io/components/index.html#dialog-section)

In FlexJS dialog is represented by class **Dialog** with additional helper classes which defines containers for title, content and actions.

* Dialog:  
  * `<mdl:Dialog />`

   * Methods:  
     * `show` 
     Displays the dialog element.

     NOTE: It seems MDL does not support non modal dialogs, since there's no examples and dialogs are always added to "document.body"
     * `showModal` 
     Displays the dialog element and makes it the top-most modal dialog
     * `close` 
     Closes the dialog element

* DialogTitle:  
  * `<mdl:DialogTitle />`(Optional)

  Defines the title container in the dialog.
   * Properties:  
     * `text` (String)
      Assigns appropriate text to dialog title

* DialogTitle:  
  * `<mdl:DialogTitle />`

  Defines the title container in the dialog.

