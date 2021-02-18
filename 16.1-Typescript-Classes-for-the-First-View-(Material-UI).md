- Preparation steps to first run Dm04WebApp
    - Set up default constructor of LitDbContext

```java
        public LitDbContext() : base("name=LitConnection") { }
```
    - Set up connection strings in the Web.config
```xml
    <add name="DefaultConnection"
         connectionString="Data Source=SRV2016SQL2019;Initial Catalog=AAspNetStorage;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD"
         providerName="System.Data.SqlClient" />
    <add name="LitConnection" 
         connectionString="Data Source=SRV2016SQL2019;Initial Catalog=AALitStorage;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD" 
         providerName="System.Data.SqlClient" />
```
    - Db Migration is not used for this demo app. Instead the following code have been executed in the small console app to create  Data Base on the SQL server

```java
        Database.SetInitializer(new DropCreateDatabaseAlways<LitDbContext>());
        LitDbContext db = new LitDbContext();
        db.LitGenreDbSet.FirstOrDefault();
        MessageBox.Show("The database was successfully created.", "Done", 
            MessageBoxButton.OK, MessageBoxImage.Information);
        Database.SetInitializer(new CreateDatabaseIfNotExists<LitDbContext>());
```

    - Copy URL of Dm04WebApp.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki016s03.png)

    - Open "AngularMatDemo\src\app\shared\services\app-glbl-settings.service.ts"
    - Modify getWebApiPrefix() and getSecurityWebApiPrefix() methods with a new URL value 
```java
    public getWebApiPrefix(vwNm: string): string {
        let reslt: string = '';
        if(!(vwNm === null)) {
            if(!(vwNm === null)) {
                //
                // here: defining url by ViewName
                //
                reslt = 'https://localhost:44312/';     // new URL value 
            }
        }
        return reslt;
    } 
    public getSecurityWebApiPrefix(): string {
        return 'https://localhost:44312/';              // new URL value 
    } 
```

- To Generate Typescript classes for the first View
    - Run Visual Studio and Open “AngularMatDemoSolution” solution
    - Create two folders in the “src/app” folder
        - components/lit-genre-view
        - services/lit-genre-view
    - Right Click
        - "src/app"- folder
    - And select “Add/JavaScript Wizard” menu item to open the Wizard dialog

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki016s01.png)

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki016s02.png)

    - Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1005.png)

    - Click “Next”-button

- On the third page of the dialog the developer should select the View. Select:
    - “LitGenreView“. 
- In the left panel select “UI List Properties” node and check Shown for both:
    - GenreId
    - GenreName

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1006.png)

- In the left panel of the same page of the dialog select “UI Form Properties” node and check Shown for both properties. Set “InputType” as it is shown on the slide. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1007.png)

    - Click “Next”-button

- On the fourth page click  “batch processing”-button. “Batch actions” dialog will be shown.
    - Select “01100-Intefaces.json”
    - Click “Start”-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1008.png)

    - Close both dialogs
- Right Click
    - src/app/services/lit-genre-view
    - And select “Add/JavaScript Wizard” menu item to open the Wizard dialog.
    - Repeat all the steps until the “Batch Actions” dialog box appears.
    - Note:
        - The developer should not define again
            - “UI List Properties”
            - “UI Form Properties”
        - All settings were saved during the first batch
    - In “Batch actions” dialog
        - Select “01400-WebApiService.json”
        - Click “Start”-button
        - Close both dialogs
- Right Click
    - src/app/components/lit-genre-view
    - And select “Add/JavaScript Wizard” menu item to open the Wizard dialog.
    - Repeat all the steps until the “Batch Actions” dialog box appears.
    - Note:
        - The developer should not define again
            - “UI List Properties”
            - “UI Form Properties”
        - All settings were saved during the first batch.
- In “Batch actions” dialog
    - Select **“01420-SForm.json”**
      - Click “Start”-button
    - Select **“01500-EForm.json”**
      - Click “Start”-button
    - Select **“01600-LForm.json”**
      - Click “Start”-button
    - Close both dialogs
- open "src\app\app.component.html"-file and go to the end of the file
  - temporary comment the line "```<router-outlet></router-outlet>```"
  - temporary add the line "```<app-lit-genre-view-lform></app-lit-genre-view-lform>```"
```html
      </mat-toolbar>

         <!-- <router-outlet></router-outlet> -->
         <app-lit-genre-view-lform></app-lit-genre-view-lform>
    </mat-sidenav-content>
  </mat-sidenav-container>
```
- open "src\app\app.module.ts"-file 
  - temporary add "import"-operator
```javascript
import { LitGenreViewLModule } from './components/lit-genre-view/lit-genre-view-l.module'; // this line was added temporarily
```
  - temporary modify "imports"-vector inside @NgModule(...)-operator
```javascript
  imports: [
    BrowserModule,
    BrowserAnimationsModule,
    AppRoutingModule,
    AppMaterialModule,
    AppFormatterModule,
    AppFlexLayoutModule,
    HttpClientModule,

    LitGenreViewLModule, // this line was added temporarily
  ],
```
- run Dm04WebApp
- run AngularMatDemo (with a  command: "ng serve -o")

Here is a result:

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki016s05.png)