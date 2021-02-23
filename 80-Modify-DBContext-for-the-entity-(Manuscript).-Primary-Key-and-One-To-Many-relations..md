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
    - The developer is on the second page. Now select the "Dm02Context" project and the "LitDbContext" context that has already been created. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/img0509.png)

    - Click “Next” 
- Step #3:
    - On the third page select “Dm01Entity”-project and “LitManuscript”-entity. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s01.png)

    - Click “Add required property to DbContext”
        - `DbSet<LitManuscript>`
    - property will be added to the context
- Step #4:
    - On the same third page, the “Modify”-button became available. 
    - The developer must explicitly define the primary key. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s02.png)

    - Click “Modify”
- Step #5:
    - Add ”ManuscriptId” to the primary key list. The order is important!
    - Select “HasKey.Net.cs.t4” template
    - Click “Create(Modify)” button. It will add Fluent Api definition of the primary key for “LitManuscript”.

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s03.png)

```csharp
    modelBuilder.Entity<LitManuscript>().HasKey(p => p.ManuscriptId);
```
**Click "Next"-button**. You are on the third page again

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s04.png)

to define one-to-many (optional-to-many) relation click "Next"-button
- Step #6:
  - On the "Foreign Key"-page select "Author" and click "Next"-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s05.png)

- Step #7:
  - On the "Create (Modify) Foreign Key"-page 
    - select "AuthorIdRef" field
    - One-to-many
    - select "OneToCollection.Net.cs.t4"
    - click "Create(Modify)"-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s06.png)

It will add Fluent Api definition of the foreign key.
```csharp
            modelBuilder.Entity<LitManuscript>().HasRequired(d => d.Author)
                .WithMany(m => m.Manuscripts)
                .HasForeignKey(d => d.AuthorIdRef);
```
**Click "Next"-button**. You are on the third page again

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s04.png)

to define second one-to-many (optional-to-many) relation click "Next"-button

- Step #8:
  - On the "Foreign Key"-page select "Genre" and click "Next"-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s07.png)

- Step #9:
  - On the "Create (Modify) Foreign Key"-page 
    - select "GenreIdRef" field
    - One-to-many
    - select "OneToCollection.Net.cs.t4"
    - click "Create(Modify)"-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s08.png)

It will add Fluent Api definition of the foreign key.
```csharp
            modelBuilder.Entity<LitManuscript>().HasRequired(d => d.Genre)
                .WithMany(m => m.Manuscripts)
                .HasForeignKey(d => d.GenreIdRef);
```

**Click "Next"-button**. You are on the third page again

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s04.png)

to define second one-to-many (optional-to-many) relation click "Next"-button

- Step #8:
  - On the "Foreign Key"-page select "Dialect" and click "Next"-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s09.png)

- Step #9:
  - On the "Create (Modify) Foreign Key"-page 
    - select "DialectIdRef" field
    - One-to-many
    - select "OneToCollection.Net.cs.t4"
    - click "Create(Modify)"-button

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki080s10.png)

It will add Fluent Api definition of the foreign key.
```csharp
            modelBuilder.Entity<LitManuscript>().HasRequired(d => d.Dialect)
                .WithMany(m => m.Manuscripts)
                .HasForeignKey(d => d.DialectIdRef);
```
- Step #10 (Optional):
    - Open “LitDbContext.cs” file
    - Find the constructor and change as follows:
    ```csharp
        public LitDbContext()
          : base("name=LitConnection")
        {
        }
    ```


