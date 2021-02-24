- Note: Identity issue
  - Since AuthorId is an Identity field we set InputType New=ReadOnly 
  - On the other hand AuthorId is a required field. It means AuthorId should be deffined before sending to the Backend.
  - To make sure that AuthorId is defined with a default value open the file

` src\services\lit-author-view\lit-author-view.service.tsx `

     find `addone` method

`addone(item: ILitAuthorView): Observable<ILitAuthorView> {...}`

     and make sure that Identity filed is correctly defined with a default value
```javascript
        if(!(typeof item === 'undefined')) {
            if(!(item === null)) {
                if(typeof item.authorId === 'undefined') {
                    item['authorId'] = 0;
                }
                if(item.authorId === null) {
                    item['authorId'] = 0;
                }
            }
        }
```