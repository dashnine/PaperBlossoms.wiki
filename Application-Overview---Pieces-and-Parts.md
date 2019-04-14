# Main
The main.cpp file is a thin shell that launches the application (MainWindow).  It is also responsible for installing the translation files for the locale.

# MainWindow
This is the main Class for the application.  It stores data needed for MainWindow tables in QStandardItemModels, and contains the bulk of the UI.  
*  The UI is populated in a **populateUI** function -- the contents of each window in the UI is regenerated from scratch any time a change is made.  
* Changes from launched dialogs add information to the **Character** class, which represents the current character.
* **RecalcRank** and **RecalcTitle** are used to iterate over advances and determine the current state of the title and curriculum.
* When a character is ready to be saved, it is loaded into a PBOutputStruct, and passed to the RenderDialog.

# NewCharacterWizard
This is the dialog for generation of a new character.  The Wizard class is a thin layer that loads seven NewCharacterWizardPages, which represent the 7 parts of the 'Twenty Questions' process.  At the end of the wizard, MainWindow gets the result of the wizard and uses it to populate the Character file.

# AddAdvanceDialog, AddTitleDialog, AddAdvDisadvDialog, and AddItemDialog
These provide user options for their respective entities, then add them to the character on return.

# DataAccessLayer
All calls to the database happen here.

# RenderDialog
This accepts a PBOutputStruct and renders the character.  It takes an HTML tempalate stored in the application Resource, and then injects character info (along with some supporting HTML) into the template.