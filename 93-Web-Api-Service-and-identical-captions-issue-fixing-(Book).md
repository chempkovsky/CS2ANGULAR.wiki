- Before generating Web Api service the developer must define the set of View’s properties that 
  - will be used for filtering 
- and the set of View’s properties that 
  - will be used for sorting.
- To Generate Web Api service
    - Run Visual Studio and Open  “AngularMatDemoSolution” (or "AngularNgbDemoSolution" or "AngularNgbAwesomeDemoSolution")  solution
    - Right Click “Controllers”-folder of the “Dm04WebApp”-project and select “WebApiServices Wizard” menu item to open the Wizard dialog

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0703.png)

    - Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)
    - Click “Next”-button
- On the third page of the dialog the developer should select the View. 
    - Select:
        - LitBookView 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki082s01.png)

- On the third page of the dialog the developer should define Properties for filtering and sorting. For our view, “Is used by filter” and “Is used by sorting” must be checked for all fileds (for demo purpose only):

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki093s02.png)

- On the third page of the dialog the developer should define the Web Api methods to generate. For our view all methods is checked

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki093s03.png)

Before generating WebapiService-code please consult "88 Identical captions and titles issue" https://github.com/chempkovsky/CS2ANGULAR/wiki/88-Identical-captions-and-titles-issue-fixing-(Manuscript)

- There are three "Country"-fileds which have identical captions and titles
  - Publisher.Country
  - Manuscript.Dialect.Country
  - Author.Country
- To rename captions
  - Expand ROOT/properties/PCContryName/Attributes/Display and modify the nodes:
    - Description
    - Name
    - Short Name
    - Prompt
  - by adding "Publisher"-word

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki093s04.png)

  - Expand ROOT/properties/MACContryName/Attributes/Display and modify the nodes:
    - Description
    - Name
    - Short Name
    - Prompt
  - by adding "Author"-word

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki093s05.png)

  - Expand ROOT/properties/MDCContryName/Attributes/Display and modify the nodes:
    - Description
    - Name
    - Short Name
    - Prompt
  - by adding "Dialect"-word

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki093s06.png)

    - Click “Next”

- On the fourth page of the dialog the developer should select T4-script to generate Web Api Service. Only “DefaultWebApiService.cs.t4” must be selected for this purpose. Other scripts are used for the security

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0708.png)

    - Click “Next”

- On the fifth page of the dialog the developer should click “Save” and close the dialog.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0709.png)

- Note:
    - The Wizard’s repo file is updated only when you click “save” button

- After generating very first Web Api service the developer must add references on Entity’s, Context’s and View’s projects.
    - In out case, we should add references on
        - Dm01Entity
        - Dm02Context
        - Dm03Views    

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0710.png)
