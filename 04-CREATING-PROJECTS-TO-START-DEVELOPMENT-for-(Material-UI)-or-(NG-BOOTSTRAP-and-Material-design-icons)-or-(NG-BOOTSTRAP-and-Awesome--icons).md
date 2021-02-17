## Any web application has two main parts:
- Client side
- Server side

This presentation explains how to create projects **for the client and server sides**.
- Let's start by organizing folders:
  - **Suppose**, the root folder name for all projects will be

     `C:\Development\AngularDemo`

### Client side: Create a Angular project named "AngularMatDemo" to use the Material UI library and Material design icons.
- For more information, please visit ANGULAR MATERIAL and MATERIAL DESIGN ICONS sites

https://material.angular.io/

https://material.io/resources/icons/?style=baseline

- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
```java
      cd c:\Development\AngularDemo
```
- Step #3
  - To create the project enter the command:
```java
      ng new AngularMatDemo
```
    - Select Angular routing = yes
    - Select Stylesheet format = css
- Step #4
  - enter command
```java
         cd AngularMatDemo
```
- Step #5
  - enter command
```java
   ng add @angular/material
```

    - Choose Analytics  = no
    - Choose “Indigo/Pink”
    - Set up global Angular Material typography styles = yes
    - Set up browser animations for Angular Material = yes

- Step #6
-   enter command
```java
   npm i -s @angular/flex-layout@9.0.0-beta.31 @angular/cdk
```

### Client side: Create a Angular project named "AngularNgbDemo" to use NG BOOTSTRAP UI library and Material design icons.
- For more information, please visit NG BOOTSTRAP and MATERIAL DESIGN ICONS sites

https://ng-bootstrap.github.io/

https://material.io/resources/icons/?style=baseline

- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
```java
      cd c:\Development\AngularDemo
```
- Step #3
  - To create the project enter the command:
```java
      ng new AngularNgbDemo
```
    - Select Angular routing = yes
    - Select Stylesheet format = css
- Step #4
  - enter command
```java
         cd AngularNgbDemo
```
- Step #5
  - enter command
```java
   npm install material-design-icons
```
- in the file styles.css add the following line: 
```java
   @import '~material-design-icons/iconfont/material-icons.css'; 
```

- Step #6
-   enter command
```java
   npm i -s @angular/flex-layout@9.0.0-beta.31 @angular/cdk
```

### Step #7
-   enter command
```java
   ng add @ng-bootstrap/ng-bootstrap
```

### Client side: Create a Angular project named "AngularNgbAwesomeDemo" to use NG BOOTSTRAP UI library and Awesome icons.
-For more information, please visit NG BOOTSTRAP and AWESOME ICONS sites
https://ng-bootstrap.github.io/

https://www.npmjs.com/package/@fortawesome/angular-fontawesome

- Step #1
  - Run Windows command prompt cmd.exe
- Step #2
  - enter command:
```java
      cd c:\Development\AngularDemo
```
- Step #3
  - To create the project enter the command:
```java
      ng new AngularNgbAwesomeDemo
```
    - Select Angular routing = yes
    - Select Stylesheet format = css
- Step #4
  - enter command
```java
         cd AngularNgbAwesomeDemo
```
- Step #5
  - enter command for angular 9.x
```java
   ng add @fortawesome/angular-fontawesome@0.6.1
```
- or enter command for angular 10.x
```java
   ng add @fortawesome/angular-fontawesome@0.7
```
- or enter command for angular 11.x
```java
   ng add @fortawesome/angular-fontawesome@0.8
```

- choose:
  - free regular icons (far for fontawesome-free-regular)
  - free solid icons (fas for fontawesome-free-solid)
  - free brands icons (fab for fontawesome-free-brands)

- Step #6
-   enter command
```java
   npm i -s @angular/flex-layout@9.0.0-beta.31 @angular/cdk
```

### Step #7
-   enter command
```java
   ng add @ng-bootstrap/ng-bootstrap
```


## Creating C# projects for the Server side.
- CS2ANGULAR is solution level tool. So, let's create four projects, one for each type of object (**Only for cross-project demonstration**):
  - Dm01Entity for Entities Framework Entity classes
  - Dm02Context for Entities Framework DB Context Classes
  - Dm03Views for Views (or ViewModels)
  - Dm04WebApp for Web-Api services
#### Creating Blank Solution.
  - Run Visual Studio
  - Click File/New/Project menu item
  - In the dialog select “**Blank Solution**” and click “next”
  - Enter “AngularMatDemoSolution” for the Solution name
    - or "AngularNgbDemoSolution"
    - or "AngularNgbAwesomeDemoSolution"
  - Select “C:\Development\AngularDemo” for the location
  - Click “Create”
#### Creating "ServerProjects" Solution folder.
  - Run Visual Studio
  - Open “AngularMatDemoSolution” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Solution Folder”-menu item
  - name the folder as "ServerProjects"

#### Creating C# project for Entity classes (Server side).
- Dm01Entity for Entities Framework Entity classes:
  - Run Visual Studio
  - Open “AngularMatDemoSolution” solution
  - In the Solution Explorer right-click "ServerProjects"-folder of the solution node and select “Add New Project”-menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - Enter “Dm01Entity” for the Project name
  - Click “Create”
#### Creating C# project for Entity Framework Dbcontext classes (Server side).
- Dm02Context for Entity Framework dbcontext classes:
  - Run Visual Studio
  - Open “AngularMatDemoSolution” solution
  - In the Solution Explorer right-click "ServerProjects"-folder of the solution node and select “Add New Project”-menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - Enter “Dm02Context” for the Project name
  - Click “Create”
#### Creating C# project for Views(or ViewModels) classes (Server side).
- Dm03Views for for Views (or ViewModels) :
  - Run Visual Studio
  - Open “AngularMatDemoSolution” solution
  - In the Solution Explorer right-click "ServerProjects"-folder of the solution node and select “Add New Project”-menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - In the dialog select “Class library (.Net Framework)” and click “next”
  - Enter “Dm03Views” for the Project name
  - Click “Create”
#### Creating C# projects for Web-Api services (Server side).
- Dm04WebApp for Web-Api services:
  - Run Visual Studio
  - Open “AngularMatDemoSolution” solution
  - In the Solution Explorer right-click "ServerProjects"-folder of the solution node and select “Add New Project”-menu item
  - In the dialog select “Asp.Net Web Application (.Net Framework)” and click “next”
  - Enter “Dm04WebApp” for the Project name
  - Click “Create”
  - On the “Create a New Asp.Net Web Application”-dialog
  - Select Web Api
  - Under “Authentication” click change and select
  - Individual user account
  - Click “Create”
## PREPARATION STEPS AFTER CREATING PROJECTS (Server side).
- Step #1:
    - Run Visual Studio 2019
    - Open the “AngularMatDemoSolution” solution, which is located in the folder:
        - C:\Development\AngularDemo
    - Remove "Class1.cs" from each project:
    - Dm01Entity
    - Dm02Context
    - Dm03Views
- Step #3:
    - Run Visual Studio 2019
    - Open the “AngularMatDemoSolution” solution, which is located in the folder:
        - C:\Development\AngularDemo
    - Add “Literature” folder to each project:
        - Dm01Entity
        - Dm02Context
        - Dm03Views
- Step #4:
    - Open the “AngularMatDemoSolution” solution
    - Add reference to
        - System.ComponentModel.DataAnnotations
    - to each project:
        - Dm01Entity
        - Dm02Context
        - Dm03Views
- Step #5:
    - Open the “AngularMatDemoSolution” solution
    - For Dm02Context project add the following NuGet package:
        - EntityFramework
    - For Dm03Views project add the following NuGet package:
        - Newtonsoft.Json
    - For Dm04WebApp project add the following NuGet package:
        - Microsoft.AspNet.WebApi.Cors
- Step #6:
    - Open the “AngularMatDemoSolution” solution
    - In Dm04WebApp project open file:
        - App_Start\WebApiConfig.cs
        - Add “using”:
            - using System.Web.Http.Cors;
        - In the body of the “Register” method add:
            - `config.EnableCors(new EnableCorsAttribute("*", headers:"*", methods:"*"));`
    - In Dm04WebApp project open file:
        - Providers\ApplicationOAuthProvider.cs
        - In the body of the “GrantResourceOwnerCredentials” method add:
          - `context.OwinContext.Response.Headers.Add("Access-Control-Allow-Origin", new[] { "*" });`

- Step #7:
    - It is highly recommended to install in your network or virtual environment the following software:
        - MSSQL 2019 Developer Edition (Free Server)
        - SQL Server Management Studio 18.5 (Free Studio)

## Adding "client side"-project to Visual Studio Solution.
#### Creating "ClientProjects" Solution folder.
  - Run Visual Studio
  - Open “AngularMatDemoSolution” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Solution Folder”-menu item
  - name the folder as "ClientProjects"
#### Adding Angular project "ClientProjects" Solution folder.
  - Run Visual Studio 2019
  - Open the “AngularMatDemoSolution” solution, which is located in the folder:
        - C:\Development\AngularDemo
-   In the solution explorer right click "ClientProjects"-folder of the solution node and select “Add/Existing Web site”-menu item
-   In the dialog select the folder:
```java
   C:\Development\AngularDemo\AngularMatDemo\src
```
-   Note: DO NOT select a folder for the entire angular application:
```java
   C:\Development\AngularDemo\AngularMatDemo
```

## The projects of Visual Studio Solution.

![DB structure](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki04s01.png)
