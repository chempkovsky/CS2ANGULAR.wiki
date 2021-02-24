- Please take a close look at two last slides of the article
  - 94.XXX Typescript Classes for Book View (XXX)

https://github.com/chempkovsky/CS2ANGULAR/wiki/94.1-Typescript-Classes-for-Book-View-(Material-UI)

- "Publication date"-column has a time suffix="12:00:00AM"

- On the other hand, "Completion date"-column is shown without time suffix. 
- Look at the last slide of the article: 83.XXX 83.1 Typescript Classes for Manuscript View (XXX)

https://github.com/chempkovsky/CS2ANGULAR/wiki/83.1-Typescript-Classes-for-Manuscript-View-(Material-UI)


Let's look at the CompletionDate-field of LitManuscript-entity
````csharp
 [Display(Description = "Date Of Manuscript Completion (not Required)", Name = "Completion Date", Prompt = "Enter Completion Date", ShortName = "Completion Date")]
 [DataType(DataType.Date)]
 [Required]
 public DateTime CompletionDate { get; set; }
````
And let's look at the PublicationDate-field of LitBook-entity
````csharp
 [Display(Description = "Publication Date", Name = "Publication Date", Prompt = "Enter Publication Date", ShortName = "Publication Date")]
 public DateTime PublicationDate { get; set; }
````
CompletionDate-field of LitManuscript-entity has additional attribure
````csharp
 [DataType(DataType.Date)]
````
**It affects formatting!!!!!**