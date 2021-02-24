- Navigate to Manuscript (lform)
- With "Table columns"-context menu 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s01.png)

- Open "Table columns"-dialog and check "Country"-column for Author and "Country"-column for Dialect

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s02.png)

- As a result we have two columns with Identical titles

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s03.png)

- With "Modify Item"-context menu 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s04.png)

- Open Modify Item dialog. As a result we have two controls with Identical captions

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s05.png)

### To fix this Issue
- Right click `src\app\components\lit-manuscript-view\components\sform\`-folder
- With a context menu open `Javascripts Wizard`

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s08.png)

- As usual, on the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s080.png)

    - Click “Next”-button

- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1005.png)

    - Click “Next”-button

- On the third page of the dialog the developer should select the View. Select:
    - “LitManuscriptView“. 

- Expand `ROOT/properties/DCContryName/Attributes/Display` and modify the nodes:
  - Description
  - Name
  - Short Name
  - Prompt 
- by adding "Dialect"-word

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s10.png)

- Expand `ROOT/properties/ACContryName/Attributes/Display` and modify the nodes:
  - Description
  - Name
  - Short Name
  - Prompt 
- by adding "Author"-word

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s11.png)

- Click `Next >>`-button
- On the next page select "1420-Sform.component.ts"-action type and click "Next"-button

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s12.png)

- select "SearchFormForView.ts.t4" (or "SearchFormForView.ngb.ts.t4") and click "Next"-button

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s13.png)

- On the last page click "Save"-button

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s14.png)

**"Save" operation updates json-repo file.**

**Only AFTER THIS STEP you should run batch operations**.
The batch operations always ignore changes applied to ViewModel properties. So, we executed "one file"-operation and save the result. "Save"-operation makes our changes persistent.

- Close the wizard
- right click `src\app\components\lit-manuscript-view\`-folder
- run Javascripts Wizard
- using batch operations regenerate
  - sform
  - eform
  - lform

- As a result we have

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s15.png)

- and

 ![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki088s16.png)

### Note:
- Talking about renaming captions prompts and titles. You can accomplish this task with "WebApiServices"-wizard as well.