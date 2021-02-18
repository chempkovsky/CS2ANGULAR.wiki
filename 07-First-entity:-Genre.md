According to the Database structure 
(https://github.com/chempkovsky/CS2ANGULAR/wiki/05-database-structure-for-which-we-are-creating-the-application)

And according to the rules defined in the article "06 Development Process Cycle"
(https://github.com/chempkovsky/CS2ANGULAR/wiki/06-The-development-process-cycle)

we can start with any entity from the list: **Edition, Genre, Country and Language**

Let's start with Genre

- Step #1:
  - Run Visual Studio and Open “AngularMatDemoSolution”(or "AngularNgbDemoSolution" or "AngularNgbAwesomeDemoSolution") solution
    - Right Click “Literature” of the **“Dm01Entity”**-project
    - Select **“Add/Class”** menu item
    - In the dialog enter the name for the class
    - LitGenre
    - Click **“Add”**
- Step #2:
  - Open LitGenre file and modify the body of the class as it is shown on the slide

````csharp
public class LitGenre {
    [Display(Description = "Row id", Name = "Id of the genre", Prompt = "Enter Genre Id", ShortName = "Genre Id")]
    [Required]
    public int GenreId { get; set; }

    [Display(Description = "Name of the genre", Name = "Name of the genre", Prompt = "Enter Genre Name", ShortName = "Genre Name")]
    [StringLength(20, MinimumLength = 3, ErrorMessage = "Invalid")]
    [Required]
    public string GenreName { get; set; }
}
````