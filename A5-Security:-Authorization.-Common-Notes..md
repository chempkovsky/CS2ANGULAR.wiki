Authorization can be characterized as role-based authorization with an extension that uses a bit mask vector. It means that the client side does not use the roles to define permissions for the given user. Instead, the client side receives a vector of permission bit masks. Right after login, the client side sends request for such a vector. For every ViewModel (ViewModel is in terms of current documentation) the client app requires four bits: Select bit, Add bit, Update bit and Delete bit. All bit groups are combined into bytes, then into words, and then into integers. The vector of integers is saved in the "perms"-variable of the `app-glbl-settings.service`-service.
````javascript
public perms: number[] = [0,0,0,0,  0,0,0,0,  0,0,0,0,  0,0, ...  0,0,0];
````
In addition, each ViewModel must be assigned a unique id
````javascript
    public vwModels:  { [key: string]: number } = {
        /*        
                'LitAuthorView': 0,
                'LitBookView': 1,
                'LitCountryView':2,
                'LitDialectView':3,
                'LitEditionView':4,
                'LitGenreView':5,
                'LitLanguageView':6,
                'LitManuscriptView':7,
                'LitPublisherView':8,
        */
    };
````
And the last thing, `app-glbl-settings.service`-service has a method that returns permission bitmask for the give ViewModel
````javascript
    getViewModelMask(vwModel: string): number {
      return 15; // delete this line when vwModels is ready
      let pk = this.vwModels[vwModel];
      if(typeof pk === 'undefined') return 0;
      let rid: number = Math.floor(pk/7);
      if(rid >= (this.perms.length-3))  return 0; 
      let sft: number = (pk - rid * 7) * 4;
      let rslt = this.perms[rid];
      if(sft > 0) {
        rslt = this.perms[rid] >> sft;
      }
      return rslt; 
    }
````
As it was mentioned in "A4"-article, all generated components have a reference on to `app-glbl-settings.service`-service. For instance:
````javascript
export class LitGenreViewEformComponent implements OnInit, IEventEmitterPub {
    ...
    constructor(private frmSrvLitGenreView: LitGenreViewService, public dialog: MatDialog, protected appGlblSettings: AppGlblSettingsService ) {
    ...
````
lform component has `permMask`-var which is used by menu items
````javascript
    permMask: number = 0;
    ngOnInit() {
        this.permMask = this.appGlblSettings.getViewModelMask('LitEditionView');
    
        this.onRowMenuItemsData();
        this.onTableMenuItemsData();
        this.isOnInitCalled = true;
    }

    onRowMenuItemsData() {
        let tmp: Array<IMenuItemData> = [
          {id: 'update', caption: 'Modify Item', iconName: 'edit', iconColor: 'primary', enabled: true },
          {id: 'delete', caption: 'Delete Item', iconName: 'delete_forever', iconColor: 'warn', enabled: true}
        ];
        tmp = tmp.concat(this._rowCommands);
        tmp[0].enabled = this._canUpdate && ((this.permMask & 4) === 4);
        tmp[1].enabled = this._canDelete && ((this.permMask & 2) === 2);
        this.rowMenuItemsData = tmp;
    }
    onTableMenuItemsData() {
        let tmp: Array<IMenuItemData> = [
            {id: 'add', caption: 'Add Item', iconName: 'create', iconColor: 'primary', enabled: true},
        ];
        tmp = tmp.concat(this._tableCommands);
        tmp[0].enabled = this._canAdd && ((this.permMask & 8) === 8);
        this.tableMenuItemsData = tmp;
    }
````

Navigation aware components have `permMask`-var as well. For instance, for "list"-form:
````javascript
    permMask: number = 0;
    ngOnInit() {
        this.permMask = this.appGlblSettings.getViewModelMask('LitManuscriptView');
        this.tableMenuItemsData[0].enabled = ((this.permMask & 8) === 8);
````

The last thing to note is that the "app-glbl-settings.service.ts" is used to implement navigation permission globally. At the end of the "app-glbl-settings.service.ts" you will find:

````javascript
@Injectable({
  providedIn: 'root'
})
export class AppGlblSettingsServiceActivator implements CanActivate {
    constructor(protected appGlblSettings: AppGlblSettingsService) {}
    
    canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
        return this.appGlblSettings.canActivateChild(route, state);
    }
}
````

Talking about frontend, all is ready.

Talking about backend, the Web Api methods must be protected with [Role]-attributes.

### What part is not implemented yet?
We need a few Admin pages to assign roles to the user, to define permission bitmasks for each role. Of course, we need a small database to persist permission bitmasks. 

**All next "Authorization" articles will explain of how to generate such an Admin pages, small database and Web Api services.**

### Note:
"A3 FeatureScripts Wizard" article described modeling and code generation for the features. Feature objects require permission bitmasks as well. The difference is that the Feature only needs one permission bit. 

The "Authorization" code we are going to generate **includes Feature protection** as well.
