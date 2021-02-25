Security has two aspects: Authentication and Authorization

### Authentication
**Authentication implemented using OAuth 2.0 Bearer Token Usage.**
Executing “00200-app-glbl-auth.json” (or 00200-app-glbl-authNGB.json or 00200-app-glbl-authNGB-awesome.json) generates a basic ready to use implementation of such authentication.
Please consult 12.xx and 14.xxx articles to clarify how to use "ContextLevelBatch"-script.

- Authentication consists of:
  - `src\app\shared\services\app-glbl-login.service.ts` to call backend Web Api services
  - `src\app\shared\services\app-glbl-settings.service.ts` to hold **Bearer Token** which is returned after login. (It's `AuthInfo`-property and `UserName`-property)
  - `src\app\shared\services\app-glbl-settings.service.ts` to define http headers for other requests to backend services. (It's `getAuthInfoHeader()`-method)
  - `src\app\shared\components\app-glbl-chngpswd`-page to change password
  - `src\app\shared\components\app-glbl-login`-page to login
  - `src\app\shared\components\app-glbl-logout`-page to logout
  - `src\app\shared\components\app-glbl-register`-page to register
  - `src\app\app.component.ts' application component which has global menu item

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A4s01.png)

### Important "persistence" note:
As it was mentioned above `src\app\shared\services\app-glbl-settings.service.ts`-service holds **Bearer Token** in a local variable **which is not persistent**!!!

````javasccript 
    protected authInfo: any = null;
    public getAuthInfo(): any {
        return this.authInfo;
    };
    public setAuthInfo(info: any): void {
        if(typeof info === 'undefined') {
            this.authInfo = null;
        } else {
            this.authInfo = info;
        }
    }
    protected userName: string|null = null;
    public get UserName(): string|null {
        return this.userName;
    }
    public set UserName(val: string|null) {
        if(val)
            this.userName = val;
        else 
            this.userName = null;
        if(this.userMethod) this.userMethod(this.userName ? this.userName : '');
    }
````
So after reloading any page using the browser the **Bearer Token** will be lost.

![picture](https://github.com/chempkovsky/CS2REACTJS/blob/master/img/imgwiki0A4s02.png)

There is no secure standard of how to persist important information on the client side (we mean session, local storage and so on). The developer should decide how to implement such a persistence.

### Bearer Token usage note:
`src\app\shared\services\app-glbl-settings.service.ts`-service is available to any generated component. For instance:

````javasccript
export class LitGenreViewEformComponent implements OnInit, IEventEmitterPub {
    ...
    constructor(private frmSrvLitGenreView: LitGenreViewService, public dialog: MatDialog, protected appGlblSettings: AppGlblSettingsService ) {
    ...
````
On the other hand, every method that makes a Web Api call refers to `src\app\shared\services\app-glbl-settings.service.ts`-service as well. For Instance:
````javasccript
  @Injectable({
    providedIn: 'root'
  })
  export class LitGenreViewService {
    ...
    serviceUrl: string;  
    constructor(private http: HttpClient, protected appGlblSettings: AppGlblSettingsService) {
       this.serviceUrl = this.appGlblSettings.getWebApiPrefix('LitGenreView') + 'litgenreviewwebapi';  
    }
    ...
````

`src\app\shared\services\app-glbl-settings.service.ts` service is used to get URL and to prepare http headers. If **Bearer Token** is available it will be added to the header with `src\app\interceptors\app-glbl.interceptor.ts`. For instance:
````javasccript
@Injectable()
export class AppGlblInterceptor implements HttpInterceptor {
  constructor(private appGlblSettings: AppGlblSettingsService) {}
  intercept(req: HttpRequest<any>, next: HttpHandler) {
    let authInfo = this.appGlblSettings.getAuthInto();
    if(typeof authInfo === 'undefined') {
        return next.handle(req);
    }
    if(authInfo === null) {
        return next.handle(req);
    }
    if ((typeof authInfo.access_token === 'undefined') || (typeof authInfo.token_type === 'undefined')) {
        return next.handle(req);
    }
    if ((authInfo.access_token === null) || (authInfo.token_type === null)) {
        return next.handle(req);
    }
    const authReq = req.clone({ setHeaders: { Authorization: authInfo.token_type + ' ' +  authInfo.access_token} });
    return next.handle(authReq);
  }
}
````