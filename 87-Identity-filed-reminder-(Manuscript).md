- Note: Identity issue
  - Since ManuscriptId is an Identity field we set InputType New=ReadOnly 
  - On the other hand ManuscriptId is a required field. It means ManuscriptId should be deffined before sending to the Backend.
  - To make sure that ManuscriptId is defined with a default value open the file

` src\app\services\lit-manuscript-view\lit-manuscript-view.service.tsx `

     find `addone` method

`addone(item: ILitManuscriptView): Observable<ILitManuscriptView> {...}`

     and make sure that Identity filed is correctly defined with a default value
```javascript
        if(!(typeof item === 'undefined')) {
            if(!(item === null)) {
                if(typeof item.manuscriptId === 'undefined') {
                    item['manuscriptId'] = 0;
                }
                if(item.manuscriptId === null) {
                    item['manuscriptId'] = 0;
                }
            }
        }
```