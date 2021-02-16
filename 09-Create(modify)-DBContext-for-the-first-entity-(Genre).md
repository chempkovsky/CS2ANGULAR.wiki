### Using “DBContext Wizard” is absolutely necessary
The DBContext Wizard is a tool that creates or modifies an existing DBContext file. There are a lot of such tools. And the question is, "why was it created."
- The answer is as follows:
  - Other wizards (ModelViews, WebApiServices) parse the DBContext file and Entities files for their own needs. But the task of creating full-feature parser is a time consuming. On the other hand, only a few fluent api constructs are used by ModelViews, WebApiServices wizards. So, instead of creating a fully functional parser, I created a small code generator for a very short list of constructs. According to (https://www.entityframeworktutorial.net/efcore/configure-one-to-many-relationship-using-fluent-api-in-ef-core.aspx) some **fluent api** designs can be done in more than one way. To make sure that the **ModelViews and WebApiServices wizards** parse the fluent api structures correctly, a **DBContext Wizard** was developed. So, using **DBContext Wizard** is absolutely necessary. It generates fluent api constructs in a way that **ModelViews and WebApiServices wizards** parse correctly.


### Steps required to accomplish the task
- Step #1:
    - Right Click “Literature” of the “Dm02Context”-project and Select “DBContext Wizard” menu item to open the Wizard dialog

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0505.png)

    - Note:
        - On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be created.
        - Click “Next”-button

- Step #2:
        - On the second page of the dialog the developer should select existing DbContext file or create new one.
        - Since no DbContext is created, enter “LitDbContext” and click the “Create New DbContext” button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0507.png)

- Step #3:
    - On the third page of the dialog the developer should select the script to generate the code. There are two items in the list
        - DbContext.Net.cs.t4
        - DbContext.Net.Core.cs.t4

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img050801.png)


    - Select “DbContext.Net.cs.t4”
    - Click Next twice
    - Click “Save” button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img050802.png)

    - Click “Next” to get the second page
- Step #4:
    - The developer is again on the second page. Now select the "Dm02Context" project and the "LitDbContext" context that has already been created. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0509.png)

    - Click “Next” 

- Step #5:
    - On the third page select “Dm01Entity”-project and “LitGenre”-entity. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0510.png)

    - Click “Add required property to DbContext”
        - `DbSet<LitGenre>`
    - property will be added to the context

- Step #6:
    - On the same third page, the “Modify”-button became available. 
    - The developer must explicitly define the primary key. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0511.png)

    - Click “Modify”

- Step #7:
    - Add ”GenreId” to the primary key list. 
    - Select “HasKey.Net.cs.t4” template
    - Click “Create(Modify)” button. It will add Fluent Api definition of the primary key for “LitGenre”.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0512.png)

```csharp
    modelBuilder.Entity<LitGenre>().HasKey(p => p.GenreId);
```
- Step #8:
    - Open “LitDbContext.cs” file
    - Find the following method
    - `OnModelCreating(DbModelBuilder modelBuilder)`
    - And Insert the following line of code
```csharp
        modelBuilder.Entity<LitGenre>()
        .Property(p => p.GenreId)
        .HasDatabaseGeneratedOption(DatabaseGeneratedOption.None);
```
    - This gives a hint that GenreId is not an Identity

- Step #9 (Optional):
    - Open “LitDbContext.cs” file
    - Find the constructor and change as follows:
    ```csharp
        public LitDbContext()
          : base("name=LitConnection")
        {
        }
    ```
