As it mentioned in "A5"-article a small database needs to be created. We start with creating the folders.
- Create "AspNetBmSecurity"-folder under Dm01Entity.csproj project
- Create "AspNetBmSecurity"-folder under Dm02Context.csproj project
- Create "AspNetBmSecurity"-folder under Dm04WebApp.csproj project
- Right click "AspNetBmSecurity"-folder of Dm01Entity.csproj project
  - Open JavaScript Wizard 
  - On the first page click Next-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s01.png)

- On the second page 
  - select "LitDbContext"
  - click Next-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s02.png)

- On the third page 
  - select "==Context=="
  - click Next-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s03.png)

- On the fourth page 
  - click Batch processing button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s04.png)

- On the Batch processing dialog
  - select 00040-AspNetEntities.json
  - Click Start-button 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s05.png)

- close Batch processing dialog
- close JavaScript Wizard 
- Right click "AspNetBmSecurity"-folder of Dm02Context.csproj project
  - Open JavaScript Wizard 
  - On the first page click Next-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A61s01.png)

- On the second page 
  - select "LitDbContext"
  - click Next-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s02.png)

- On the third page 
  - select "==Context=="
  - click Next-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s03.png)

- On the fourth page 
  - click Batch processing button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s04.png)

- On the Batch processing dialog
  - select 00050-AspNetDbContextDev.json
  - Click Start-button 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A6s06.png)

### Note 1:

As a result you will obtain the following C# files
- aspnetdashboard.cs
- aspnetmodel.cs
- aspnetrole.cs [dummy(mock) class]
- aspnetrolemask.cs
- aspnetuser.cs [dummy(mock) class]
- aspnetusermask.cs [dummy(mock) class]
- aspnetuserroles.cs [dummy(mock) class]

and one Db context C# file
- aspnetchckdbcontext.cs [generated with aspnetdbcontext.cs.t4-script]

### Note 2:
Except AspNetDbContextDev.json there is another script: AspNetDbContextProd.json. The last script must be executed right after defining generating ViewModels.

### Note 3: 
- Some of the objects have been marked as dummy(mock) class. Here is a list.
  - 00400-aspnetrole.cs [dummy(mock) class]
  - 00410-aspnetuser.cs [dummy(mock) class]
  - 00420-aspnetuserroles.cs [dummy(mock) class]
  - 00430-aspnetusermask.cs [dummy(mock) class]

After generating ViewModels these four classes should be removed from the project.