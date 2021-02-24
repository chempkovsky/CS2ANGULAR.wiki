According to the requirements formulated by "A1 Navigation aware components (requirements)"-article we must start with "Book".

### We describe all the steps for the Book. The same steps need to be done for the other Views.
- right click "src\app\components\lit-book-view"-folder of AngularMatDemo (or AngularNgbDemo or AngularNgbAwesomeDemo)-project and run "JavaScripts Wizard"
- On the first page of the dialog the destination folder is shown. The destination folder is the folder in which the generated file will be saved.
- Click “Next”-button
- On the second page of the dialog the developer should select existing DbContext file. Select:
  - Dm02Context (project)
  - LitDbContext (context)
- Click “Next”-button
- On the third page of the dialog the developer should select the View. Select:
    - “LitBookView“. 

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A2s01.png)
- Click “Next”-button
- On the fourth page of the dialog click "Batch processing":

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A2s02.png)

### Navigation aware components with "Add/Update/Delete"-form implemented as a navigation aware page
- Preliminary steps:
  - go to "app.module.ts"-file
    - remove from "imports: []"-array the following temporary lines of code:
      - LitGenreViewLModule,
      - LitEditionViewLModule,
      - LitCountryViewLModule,
      - LitLanguageViewLModule,
      - LitDialectViewLModule,
      - LitCountryViewOModule,
      - LitPublisherViewLModule,
      - LitAuthorViewLModule,
      - LitManuscriptViewLModule,
      - LitBookViewLModule,
    - remove unused "imports":
      - import { LitGenreViewLModule } from './components/lit-genre-view/lit-genre-view-l.module';
      - import { LitEditionViewLModule } from './components/lit-edition-view/lit-edition-view-l.module';
      - import { LitCountryViewLModule } from './components/lit-country-view/lit-country-view-l.module';
      - import { LitLanguageViewLModule } from './components/lit-language-view/lit-language-view-l.module';
      - import { LitDialectViewLModule } from './components/lit-dialect-view/lit-dialect-view-l.module';
      - import { LitCountryViewOModule } from './components/lit-country-view/lit-country-view-o.module';
      - import { LitPublisherViewLModule } from './components/lit-publisher-view/lit-publisher-view-l.module';
      - import { LitAuthorViewLModule } from './components/lit-author-view/lit-author-view-l.module';
      - import { LitManuscriptViewLModule } from './components/lit-manuscript-view/lit-manuscript-view-l.module';
      - import { LitBookViewLModule } from './components/lit-book-view/lit-book-view-l.module';
  - go to "app.component.html"-file navigate to the end of the file
      - remove temporary reference onto `<app-lit-book-view-lform/>` or any other `<app-lit-xxx/>`-components
      - restore `<router-outlet></router-outlet>` - line of html


- To generate Navigation aware components with ***"Add/Update/Delete"-form implemented as a navigation aware page*** the developer runs:
  - At first
    - 01920-Rlist.json (for ***Material UI***) 
    - 01920-RlistNGB.json (for ***NG BOOTSTRAP and Material design icons***) 
    - 01920-RlistNGB-awesome.json (for ***NG BOOTSTRAP and Awesome icons***) 
  - At second
    - 01957-R-lazy.routes.json (for ***Material UI/NG BOOTSTRAP and Material design icons/NG BOOTSTRAP and Awesome icons***)
  - At third
    - Close "Batch processing"-dialog
    - With the "Select action type"-combo select "01957-R-lazy.routes.ts" and click "Next"-button
    - On the next page select "r-lazy.routes.ts.t4" and click "Next"-button
    - ***DO NOT SAVE the result*** but insert into Routes-array of "app-routing.module.ts"-file

```
//
// How to use:
//
//  <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li>                  
//
//  <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>
//
//
// 2. Do not save this file.
//
// Copy generated paths and insert into "const routes: Routes = [...] "-array
// const routes: Routes = [
//  ...
/*

    { path: 'LitBookView/:p2x0/:mode', 
        loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule),
        data: { showFilter: true, title: 'Modify(Delete) LitBookView' }  },

    { path: 'LitBookView/:mode', 
        loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule),
        data: { showFilter: true, title: 'Add LitBookView'  }  },

    { path: 'LitBookView', 
        loadChildren: () => import('./components/lit-book-view/lit-book-view-rl-lazy.module').then(m => m.LitBookViewRlLazyModule),
        data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },



*/
//
//    ...
//];
//
```
"Routes"-array becomes as follows:
```javascript
const routes: Routes = [
  { path: 'authentication', loadChildren: () => import('./shared/modules/app-glbl-security.module').then(m => m.AppGlblSecurityModule) },  

  { path: 'LitBookView/:p2x0/:mode', loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule), data: { showFilter: true, title: 'Modify(Delete) LitBookView' }  },
  { path: 'LitBookView/:mode', loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule), data: { showFilter: true, title: 'Add LitBookView'  }  },
  { path: 'LitBookView', loadChildren: () => import('./components/lit-book-view/lit-book-view-rl-lazy.module').then(m => m.LitBookViewRlLazyModule),     data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },


  { path: 'home', component: AppGlblHomeComponent }, 
  { path: '',   redirectTo: '/home', pathMatch: 'full' }, 
  { path: '**', component: AppGlblHomeComponent },
  { path: '**', component: AppGlblPagenotfoundComponent },

];
```
  - At fourth 
    - for ***Material UI*** insert
      - ``` <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a> ``` 
      - into 
      - ``` <mat-nav-list> ... </mat-nav-list> ```
      - here is a result
```html
    <mat-sidenav #drawer class="sidenav" fixedInViewport
        [attr.role]="(isHandset$ | async) ? 'dialog' : 'navigation'"
        [mode]="(isHandset$ | async) ? 'over' : 'side'"
        [opened]="(isHandset$ | async) === false">
      <mat-toolbar>Menu</mat-toolbar>
      <mat-nav-list>
        <a mat-list-item [routerLink]="['/home']" routerLinkActive="active"> <mat-icon>home</mat-icon> </a> 
        <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>
<!--
        <a mat-list-item [routerLink]="['/admin1feature']" routerLinkActive="active">Admin1</a> 
-->
      </mat-nav-list>
    </mat-sidenav>
```

  - At fourth 
    - for ***NG BOOTSTRAP and Material design icons*** insert
      - ``` <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li> ``` 
      - into 
      - ``` <nav class="navbar bg-light"> ... </nav> ```
      - here is a result

```html
  <div  style="min-height: 0px; max-height: calc(94.9vh); overflow-y: auto;" [ngbCollapse]="isSideBarCollapsed">  
    <nav class="navbar bg-light">
      <ul ngbNav  orientation="vertical">
        <li [ngbNavItem] >
          <a ngbNavLink routerLink="/home" routerLinkActive="active">  <i class="material-icons" type="button">home</i> Home </a> 
        </li>      
        <!-- <li [ngbNavItem]>
          <a ngbNavLink >Next menu item</a>
        </li>      -->
        <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li>
      </ul>
    </nav>
  </div>
```

  - At fourth 
    - for ***NG BOOTSTRAP and Awesome icons*** insert
      - ``` <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li> ``` 
      - into 
      - ``` <nav class="navbar bg-light"> ... </nav> ```
      - here is a result

```html
  <div  style="min-height: 0px; max-height: calc(94.9vh); overflow-y: auto;" [ngbCollapse]="isSideBarCollapsed">  
    <nav class="navbar bg-light">
      <ul ngbNav  orientation="vertical">
        <li [ngbNavItem] >
          <a ngbNavLink routerLink="/home" routerLinkActive="active">  <fa-icon [icon]="['fas', 'home']"></fa-icon> Home </a> 
        </li>      
        <!-- <li [ngbNavItem]>
          <a ngbNavLink >Next menu item</a>
        </li>      -->
        <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li>
      </ul>
    </nav>
  </div>
```

- here is a result
 
![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s01.png)

- and

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s02.png)

### Navigation aware components with "Add/Update/Delete"-form implemented as as a dialog
- Preliminary steps:
  - go to "app.module.ts"-file
    - remove from "imports: []"-array the following temporary lines of code:
      - LitGenreViewLModule,
      - LitEditionViewLModule,
      - LitCountryViewLModule,
      - LitLanguageViewLModule,
      - LitDialectViewLModule,
      - LitCountryViewOModule,
      - LitPublisherViewLModule,
      - LitAuthorViewLModule,
      - LitManuscriptViewLModule,
      - LitBookViewLModule,
    - remove unused "imports":
      - import { LitGenreViewLModule } from './components/lit-genre-view/lit-genre-view-l.module';
      - import { LitEditionViewLModule } from './components/lit-edition-view/lit-edition-view-l.module';
      - import { LitCountryViewLModule } from './components/lit-country-view/lit-country-view-l.module';
      - import { LitLanguageViewLModule } from './components/lit-language-view/lit-language-view-l.module';
      - import { LitDialectViewLModule } from './components/lit-dialect-view/lit-dialect-view-l.module';
      - import { LitCountryViewOModule } from './components/lit-country-view/lit-country-view-o.module';
      - import { LitPublisherViewLModule } from './components/lit-publisher-view/lit-publisher-view-l.module';
      - import { LitAuthorViewLModule } from './components/lit-author-view/lit-author-view-l.module';
      - import { LitManuscriptViewLModule } from './components/lit-manuscript-view/lit-manuscript-view-l.module';
      - import { LitBookViewLModule } from './components/lit-book-view/lit-book-view-l.module';
  - go to "app.component.html"-file navigate to the end of the file
      - remove temporary reference onto `<app-lit-book-view-lform/>` or any other `<app-lit-xxx/>`-components
      - restore `<router-outlet></router-outlet>` - line of html


- To generate Navigation aware components with ***"Add/Update/Delete"-form implemented as a navigation aware page*** the developer runs:
  - At first
    - 02020-Rdlist.json (for ***Material UI***) 
    - 02020-RdlistNGB.json (for ***NG BOOTSTRAP and Material design icons***) 
    - 02020-RdlistNGB-awesome.json (for ***NG BOOTSTRAP and Awesome icons***) 
  - At second
    - 02057-Rd-lazy.routes.json (for ***Material UI/NG BOOTSTRAP and Material design icons/NG BOOTSTRAP and Awesome icons***)
  - At third
    - Close "Batch processing"-dialog
    - With the "Select action type"-combo select "01957-R-lazy.routes.ts" and click "Next"-button
    - On the next page select "r-lazy.routes.ts.t4" and click "Next"-button
    - ***DO NOT SAVE the result*** but insert into Routes-array of "app-routing.module.ts"-file
```
//
// How to use:
//
//  <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li>                  
//
//  <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>
//
//
// 2. Do not save this file.
//
// Copy generated paths and insert into "const routes: Routes = [...] "-array
// const routes: Routes = [
//  ...
/*
    { path: 'LitBookView', 
        loadChildren: () => import('./components/lit-book-view/lit-book-view-rd-lazy.module').then(m => m.LitBookViewRdLazyModule),
        data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },
*/
//
//    ...
//];
//
```

"Routes"-array becomes as follows:
```javascript
const routes: Routes = [
  { path: 'authentication', loadChildren: () => import('./shared/modules/app-glbl-security.module').then(m => m.AppGlblSecurityModule) },  
/*
  { path: 'LitBookView/:p2x0/:mode', loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule), data: { showFilter: true, title: 'Modify(Delete) LitBookView' }  },
  { path: 'LitBookView/:mode', loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule), data: { showFilter: true, title: 'Add LitBookView'  }  },
  { path: 'LitBookView', loadChildren: () => import('./components/lit-book-view/lit-book-view-rl-lazy.module').then(m => m.LitBookViewRlLazyModule),     data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },
*/

  { path: 'LitBookView', loadChildren: () => import('./components/lit-book-view/lit-book-view-rd-lazy.module').then(m => m.LitBookViewRdLazyModule), data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },


  { path: 'home', component: AppGlblHomeComponent }, 
  { path: '',   redirectTo: '/home', pathMatch: 'full' }, 
  { path: '**', component: AppGlblHomeComponent },
  { path: '**', component: AppGlblPagenotfoundComponent },

];
```
  - At fourth 
    - for ***Material UI*** insert
      - ``` <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a> ``` 
      - into 
      - ``` <mat-nav-list> ... </mat-nav-list> ```
      - here is a result
```html
    <mat-sidenav #drawer class="sidenav" fixedInViewport
        [attr.role]="(isHandset$ | async) ? 'dialog' : 'navigation'"
        [mode]="(isHandset$ | async) ? 'over' : 'side'"
        [opened]="(isHandset$ | async) === false">
      <mat-toolbar>Menu</mat-toolbar>
      <mat-nav-list>
        <a mat-list-item [routerLink]="['/home']" routerLinkActive="active"> <mat-icon>home</mat-icon> </a> 
<!--
        <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>
-->
        <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">Dlg List of LitBookView</a>
<!--
        <a mat-list-item [routerLink]="['/admin1feature']" routerLinkActive="active">Admin1</a> 
-->
      </mat-nav-list>
    </mat-sidenav>
```



  - At fourth 
    - for ***NG BOOTSTRAP and Material design icons*** insert
      - ``` <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">Dlg List of LitBookView</a></li> ``` 
      - into 
      - ``` <nav class="navbar bg-light"> ... </nav> ```
      - here is a result

```html
  <div  style="min-height: 0px; max-height: calc(94.9vh); overflow-y: auto;" [ngbCollapse]="isSideBarCollapsed">  
    <nav class="navbar bg-light">
      <ul ngbNav  orientation="vertical">
        <li [ngbNavItem] >
          <a ngbNavLink routerLink="/home" routerLinkActive="active">  <i class="material-icons" type="button">home</i> Home </a> 
        </li>      
        <!-- <li [ngbNavItem]>
          <a ngbNavLink >Next menu item</a>
        </li>      -->

        !-- <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li>
-->
        <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">Dlg List of LitBookView</a>/li>

      </ul>
    </nav>
  </div>
```

  - At fourth 
    - for ***NG BOOTSTRAP and Awesome icons*** insert
      - ``` <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li> ``` 
      - into 
      - ``` <nav class="navbar bg-light"> ... </nav> ```
      - here is a result

```html
  <div  style="min-height: 0px; max-height: calc(94.9vh); overflow-y: auto;" [ngbCollapse]="isSideBarCollapsed">  
    <nav class="navbar bg-light">
      <ul ngbNav  orientation="vertical">
        <li [ngbNavItem] >
          <a ngbNavLink routerLink="/home" routerLinkActive="active">  <fa-icon [icon]="['fas', 'home']"></fa-icon> Home </a> 
        </li>      
        <!-- <li [ngbNavItem]>
          <a ngbNavLink >Next menu item</a>
        </li>      -->
        <!-- <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>/li>
-->
        <li [ngbNavItem] > <a ngbNavLink [routerLink]="['LitBookView']" routerLinkActive="active">Dlg List of LitBookView</a>/li>
      </ul>
    </nav>
  </div>
```

- here is a result
 
![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s03.png)

- and

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s04.png)

### Navigation aware components for Manuscript
After accomplishing all the steps above for Manuscript let's take a look at the "app-routing.module.ts". It includes paths for Book Views as well.
```javascript
const routes: Routes = [
  { path: 'authentication', loadChildren: () => import('./shared/modules/app-glbl-security.module').then(m => m.AppGlblSecurityModule) },  
/*
  { path: 'LitBookView/:p2x0/:mode', loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule), data: { showFilter: true, title: 'Modify(Delete) LitBookView' }  },
  { path: 'LitBookView/:mode', loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule), data: { showFilter: true, title: 'Add LitBookView'  }  },
  { path: 'LitBookView', loadChildren: () => import('./components/lit-book-view/lit-book-view-rl-lazy.module').then(m => m.LitBookViewRlLazyModule), data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },
*/
  { path: 'LitBookView', loadChildren: () => import('./components/lit-book-view/lit-book-view-rd-lazy.module').then(m => m.LitBookViewRdLazyModule), data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },



  { path: 'LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript/:p3x0/:mode',   loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule),  data: { showFilter: true, title: 'Modify(Delete) LitBookView' }  },
  { path: 'LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript/:mode',   loadChildren: () => import('./components/lit-book-view/lit-book-view-re-lazy.module').then(m => m.LitBookViewReLazyModule),  data: { showFilter: true, title: 'Add LitBookView'  }  },
  { path: 'LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript',   loadChildren: () => import('./components/lit-book-view/lit-book-view-rl-lazy.module').then(m => m.LitBookViewRlLazyModule),  data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },
  { path: 'LitManuscriptView/:p2x0/:mode',   loadChildren: () => import('./components/lit-manuscript-view/lit-manuscript-view-re-lazy.module').then(m => m.LitManuscriptViewReLazyModule),  data: { showFilter: true, title: 'Modify(Delete) LitManuscriptView' }  },
  { path: 'LitManuscriptView/:mode',   loadChildren: () => import('./components/lit-manuscript-view/lit-manuscript-view-re-lazy.module').then(m => m.LitManuscriptViewReLazyModule),  data: { showFilter: true, title: 'Add LitManuscriptView'  }  },
  { path: 'LitManuscriptView',   loadChildren: () => import('./components/lit-manuscript-view/lit-manuscript-view-rl-lazy.module').then(m => m.LitManuscriptViewRlLazyModule),  data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitManuscriptView' }  },

/*
  { path: 'LitManuscriptView/:depth/LitBookView/:p2x0/Manuscript',   loadChildren: () => import('./components/lit-book-view/lit-book-view-rd-lazy.module').then(m => m.LitBookViewRdLazyModule),   data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitBookView' }  },
  { path: 'LitManuscriptView',  loadChildren: () => import('./components/lit-manuscript-view/lit-manuscript-view-rd-lazy.module').then(m => m.LitManuscriptViewRdLazyModule),   data: { filterMaxHeight: 2, maxHeight: 10, showFilter: true, title:  'List of LitManuscriptView' }  },
  */


  { path: 'home', component: AppGlblHomeComponent }, 
  { path: '',   redirectTo: '/home', pathMatch: 'full' }, 
  { path: '**', component: AppGlblHomeComponent },
  { path: '**', component: AppGlblPagenotfoundComponent },

];
```
- navigation list becomes as follows:

```html
      <mat-nav-list>
        <a mat-list-item [routerLink]="['/home']" routerLinkActive="active"> <mat-icon>home</mat-icon> </a> 
<!--        
        <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">List of LitBookView</a>
        <a mat-list-item [routerLink]="['/admin1feature']" routerLinkActive="active">Admin1</a> 
-->
        <a mat-list-item [routerLink]="['LitBookView']" routerLinkActive="active">Dlg List of LitBookView</a>
        <a mat-list-item [routerLink]="['LitManuscriptView']" routerLinkActive="active">List of LitManuscriptView</a>
        
      </mat-nav-list>
```

- here is a result
 
![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s05.png)

- and

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s06.png)

- and

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki0A21s07.png)
