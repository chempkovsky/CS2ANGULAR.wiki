- Note: Identity issue
  - Since bookId is an Identity field we set InputType New=ReadOnly 
  - On the other hand bookId is a required field. It means bookId should be deffined before sending to the Backend.
  - To make sure that bookId is defined with a default value open the file

` src\services\lit-book-view\lit-book-view.service.tsx `

     find `addone` method

`addone(item: ILitBookView): Observable<ILitBookView> {...}`

     and make sure that Identity filed is correctly defined with a default value
```javascript
        if(!(typeof item === 'undefined')) {
            if(!(item === null)) {
                if(typeof item.bookId === 'undefined') {
                    item['bookId'] = 0;
                }
                if(item.bookId === null) {
                    item['bookId'] = 0;
                }
            }
        }
```