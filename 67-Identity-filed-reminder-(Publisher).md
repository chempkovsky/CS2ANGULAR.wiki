- Note: Identity issue
  - Since PublisherId is an Identity field we set InputType New=ReadOnly 
  - On the other hand PublisherId is a required field. It means PublisherId should be deffined before sending to the Backend.
  - To make sure that PublisherId is defined with a default value open the file

` src\services\lit-publisher-view\lit-publisher-view.service.tsx `

     find `addone` method

`addone(item: ILitPublisherView): Observable<ILitPublisherView> {...}`

     and make sure that Identity filed is correctly defined with a default value
```javascript
        if(!(typeof item === 'undefined')) {
            if(!(item === null)) {
                if(typeof item.publisherId === 'undefined') {
                    item['publisherId'] = 0;
                }
                if(item.publisherId === null) {
                    item['publisherId'] = 0;
                }
            }
        }
```