- Before creating angular typescript classes for the very first View, all auxiliary interfaces, services, components and modules must be in place and ready for use.
- It’s time to note that the order of generated classes is extremely important. For instance, @Component() references “html” and “scc” files. So, “html” and “scc” must be generated first.
- The second point relates to script types. All scripts are divided into two large sets:
    - The first one consists of the context level scripts. These scripts are used to generate interfaces, classes, services that are used across the Views and application level components. 
    - The second set consists of the View level scripts. They are scripts that are used to generate the code for the given view. For instance, Edit form for one View is not applicable for another one because of captions, validations and so on.
- These two large sets are organized as follows:
    - Scripts with a range of 00000-00999 are context level scripts.
    - Scripts with a range of 01000-99999 are view level scripts

- To Generate AUXILIARY angular classes
    - Run Visual Studio and Open “DmLit” solution
    - Right Click “app”-folder of the “src”-project that was created by “Add/Existing Web Site”-command. So, right click “app”-folder and select “Add/JavaScript Wizard” menu item to open the Wizard dialog    

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

   ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0805.png)

    - Click “Next”-button

- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

   ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0806.png)

    - Click “Next”-button

- On the third page of the dialog the developer should select the View. But to generate context level classes the developer must select:“==Context==“

   ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0807.png)

    - Click Next

- On the fourth page of the dialog instead of selecting the action type the developer should click batch processing button.“batch actions” dialog will be shown.

   ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0808.png)


- On the page of the “batch actions” dialog the developer should select “ContextLevelBatch.json”. Read hint about:
    - Folder selection
    - Preliminary steps
    - instructions after generation
    - Click “Start”-button

   ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0809.png)

    - Close the dialog at the end of the generation process

- Note:
    - After closing “batch actions” dialog the “Created Action types” panel has been populated with a list of created files.

   ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0810.png)

    - Close the dialog
- After creating the code, the developer should add
    - AppMaterialModule,
    - AppFlexLayoutModule
    - AppFormatterModule
    - WebServiceFilterModule,
    - HttpClientModule,
- to the import:[]-section of AppModule
