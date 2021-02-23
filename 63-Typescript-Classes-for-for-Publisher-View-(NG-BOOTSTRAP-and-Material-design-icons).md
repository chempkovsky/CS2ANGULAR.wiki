- Preparation steps to first run Dm04WebApp
    - Set up default constructor of LitDbContext

```java
        public LitDbContext() : base("name=LitConnection") { }
```
    - Set up connection strings in the Web.config
```xml
    <add name="DefaultConnection"
    connectionString="Data Source=SVR2016SQL2017;Initial Catalog=AspNetDm04WebAppSecurity;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD"
    providerName="System.Data.SqlClient" />
    <add name="LitConnection"
    connectionString="Data Source=SVR2016SQL2017;Initial Catalog=LitStorageDm04WebApp;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD"
    providerName="System.Data.SqlClient" />
```
    - Db Migration is not used for this demo app. Instead the following code have been executed in the small console app to create  Data Base on the SQL server. At the moment, tables of countries, languages and dialects must be populated with data. Please add a static class to the console app:

```java
    public static class DbHelpers
    {
        public static void PopulateCounties(this LitDbContext db)
        {
            CultureInfo[] cultureInfos = CultureInfo.GetCultures(CultureTypes.AllCultures & CultureTypes.SpecificCultures);
            foreach (CultureInfo cultureInfo in cultureInfos)
            {
                if (string.IsNullOrEmpty(cultureInfo.Name)) continue;
                RegionInfo regionInfo = new RegionInfo(cultureInfo.Name);
                if (!db.LitCountryDbSet.Any(c => (c.Iso3 == regionInfo.ThreeLetterISORegionName) && (c.Iso2 == regionInfo.TwoLetterISORegionName)))
                {
                    LitCountry сountry = new LitCountry()
                    {
                        Iso3 = regionInfo.ThreeLetterISORegionName,
                        Iso2 = regionInfo.TwoLetterISORegionName,
                        CountryName = regionInfo.EnglishName
                    };
                    db.LitCountryDbSet.Add(сountry);
                    db.SaveChanges();
                    db.Entry(сountry).State = System.Data.Entity.EntityState.Detached;
                }
            }
        }
        public static void PopulateLanguages(this LitDbContext db)
        {
            CultureInfo[] cultureInfos = CultureInfo.GetCultures(CultureTypes.NeutralCultures);
            foreach (CultureInfo cultureInfo in cultureInfos)
            {
                if (string.IsNullOrEmpty(cultureInfo.Name)) continue;
                if (!db.LitLanguageDbSet.Any(l => (l.Iso3 == cultureInfo.ThreeLetterISOLanguageName) && (l.Iso2 == cultureInfo.TwoLetterISOLanguageName)))
                {
                    LitLanguage lang = new LitLanguage()
                    {
                        Iso3 = cultureInfo.ThreeLetterISOLanguageName,
                        Iso2 = cultureInfo.TwoLetterISOLanguageName,
                        LanguageName = cultureInfo.EnglishName
                    };
                    db.LitLanguageDbSet.Add(lang);

                    db.SaveChanges();
                    db.Entry(lang).State = System.Data.Entity.EntityState.Detached;
                }
            }
        }
        public static void PopulateDialects(this LitDbContext db)
        {
            CultureInfo[] cultureInfos = CultureInfo.GetCultures(CultureTypes.AllCultures & CultureTypes.SpecificCultures);
            foreach (CultureInfo cultureInfo in cultureInfos)
            {
                if (string.IsNullOrEmpty(cultureInfo.Name)) continue;
                RegionInfo regionInfo = new RegionInfo(cultureInfo.Name);

                if (!db.LitLanguageDbSet.Any(l => (l.Iso3 == cultureInfo.ThreeLetterISOLanguageName) && (l.Iso2 == cultureInfo.TwoLetterISOLanguageName)))
                {
                    continue;
                }
                if (!db.LitCountryDbSet.Any(c => (c.Iso3 == regionInfo.ThreeLetterISORegionName) && (c.Iso2 == regionInfo.TwoLetterISORegionName)))
                {
                    continue;
                }
                if (db.LitDialectDbSet.Any(d => d.DialectId == cultureInfo.Name))
                {
                    continue;
                }
                if (!db.LitDialectDbSet.Any(d =>
                    (d.Iso3CntrRef == regionInfo.ThreeLetterISORegionName) && (d.Iso2CntrRef == regionInfo.TwoLetterISORegionName) &&
                    (d.Iso3LngRef == cultureInfo.ThreeLetterISOLanguageName) && (d.Iso2LngRef == cultureInfo.TwoLetterISOLanguageName)))
                {
                    LitDialect dialect = new LitDialect()
                    {
                        DialectId = cultureInfo.Name,

                        Iso3CntrRef = regionInfo.ThreeLetterISORegionName,
                        Iso2CntrRef = regionInfo.TwoLetterISORegionName,

                        Iso3LngRef = cultureInfo.ThreeLetterISOLanguageName,
                        Iso2LngRef = cultureInfo.TwoLetterISOLanguageName,

                        DialectName = cultureInfo.EnglishName
                    };
                    db.LitDialectDbSet.Add(dialect);
                    db.SaveChanges();
                    db.Entry(dialect).State = System.Data.Entity.EntityState.Detached;
                }
            }
        }
    }
``` 
Having "DbHelpers"-class we add four additional lines of code

```java
        Database.SetInitializer(new DropCreateDatabaseAlways<LitDbContext>());
        LitDbContext db = new LitDbContext();
        db.LitDialectDbSet.FirstOrDefault();
        MessageBox.Show("The database was successfully created.", "Done", 
            MessageBoxButton.OK, MessageBoxImage.Information);
        Database.SetInitializer(new CreateDatabaseIfNotExists<LitDbContext>());
// four lines have been added to the code
        db.PopulateCounties();
        db.PopulateLanguages();
        db.PopulateDialects();
        MessageBox.Show("The data was inserted.", "Done", MessageBoxButton.OK, MessageBoxImage.Information);

```

    - Copy URL of Dm04WebApp.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki016s03.png)

    - Open "AngularNgbDemo\src\app\shared\services\app-glbl-settings.service.ts"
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
    - Run Visual Studio and Open  “AngularNgbDemoSolution”  solution
    - Create two folders in the “src/app” folder
        - components/lit-publisher-view
        - services/lit-publisher-view
    - Right Click
        - "src/app"- folder
    - And select “Add JavaScript Wizard” menu item to open the Wizard dialog

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0162s01.png)

- Note:
    - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0162s02.png)

    - Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
    - Dm02Context (project)
    - LitDbContext (context)

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1005.png)

    - Click “Next”-button

- On the third page of the dialog the developer should select entity file. 	 
    - Select:
        - Dm01Entity 
        - LitPublisher 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki061s01.png)

    - Click “Next”-button
- On the third page of the dialog the developer should select the View. Select:
    - “LitPublisherView“. 
- In the left panel select “UI List Properties” node and check "Shown" for all
- With "Up" and "Down" buttons change the order of the fields
- Check "New Line" for "PublisherName"-property

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki063s02.png)

- In the left panel of the same page of the dialog select “UI Form Properties” node and check "Shown" for all properties. 
- With "Up" and "Down" buttons change the order of the fields as it is shown on the slide. 
- In the left panel of the same page of the dialog select “UI Form Properties” node and check "New Line" as it is shown on the slide. 
- Set “InputType” as it is shown on the slide. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki063s03.png)

    - Click “Next”-button

- On the fourth page click  “batch processing”-button. “Batch actions” dialog will be shown.
    - Select “01100-Intefaces.json”
    - Click “Start”-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img1008.png)

    - Close both dialogs

- Right Click
    - src/app/services/lit-publisher-view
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
    - src/app/components/lit-publisher-view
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
- Note #1:
    - Sform is a search form for the given View
    - Eform is an Edit form for the given View
    - Lform is a wrapper for the two forms above.
- Note #2:
    - Sform and Eform are the basic forms with all the user interface logic for the given View.
    - Other forms are wrappers for these two.

- open "src\app\app.component.html"-file and go to the end of the file
  - temporary comment the line "```<router-outlet></router-outlet>```"
  - temporary add the line "```<app-lit-publisher-view-lform></app-lit-publisher-view-lform>```"
```html
  <div style="flex: 1;min-width: 0px; padding-right: 15px;">
    <app-toasts></app-toasts> 
    <!-- <router-outlet></router-outlet> 
    <app-lit-edition-view-lform></app-lit-edition-view-lform>
    <app-lit-country-view-lform></app-lit-country-view-lform>
    <app-lit-language-view-lform></app-lit-language-view-lform>
    <app-lit-dialect-view-lform></app-lit-dialect-view-lform>
    <app-lit-country-view-o2m></app-lit-country-view-o2m>-->
    <app-lit-publisher-view-lform></app-lit-publisher-view-lform>
    
  </div>
</div>
```
- open "src\app\app.module.ts"-file 
  - temporary add "import"-operator
```javascript
import { LitPublisherViewLModule } from './components/lit-publisher-view/lit-publisher-view-l.module'; // this line was added temporarily
```
  - temporary modify "imports"-vector inside @NgModule(...)-operator
```javascript
  imports: [
    ...
    LitGenreViewLModule, // this line was added temporarily
    LitEditionViewLModule, // this line was added temporarily
    LitDialectViewLModule, // this line was added temporarily
    LitPublisherViewLModule, // this line was added temporarily
  ],
```
- run Dm04WebApp
- run AngularNgbDemo (with a  command: "ng serve -o")

Here is a result:

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0632s01.png)

and

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0632s02.png)