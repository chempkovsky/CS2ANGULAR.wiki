For Dialect-entity we defined master controls as a combo

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki049s03.png)

The number of languages is equal 236

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s01.png)

The number of countries is equal 247

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s02.png)

- Let's navigate to Dialect (lform)
  - filter by "Country Name"="unit"
  - Open "Modify Item"-dialog for the **English of United State**-row

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s03.png)

- **The "Country"-combo is not defined !!!!**

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s04.png)

- Let's open "Country"-combo

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s05.png)

- "Comoros" is a last row in the combo. I.e. the combo is not populated with "United state"-row.

### To fix the issue
- Run Visual Studio 2019 
- Open `Controllers\LitCountryViewWebApiController.cs`-file of the "Dm04WebApp"-project
````csharp
namespace Dm04WebApp.Controllers {

    [RoutePrefix("litcountryviewwebapi")]
    public class LitCountryViewWebApiController: ApiController
    {
        private int defaultPageSize = 50;
        private int minPageSize = 5;
        private int maxPageSize = 150;
        private LitDbContext db = new LitDbContext();
        [HttpGet]
        [Route("getall")]
        public IQueryable<LitCountryView> getall()
        {
````
- Set `defaultPageSize` and `maxPageSize` to 300
````csharp
namespace Dm04WebApp.Controllers {

    [RoutePrefix("litcountryviewwebapi")]
    public class LitCountryViewWebApiController: ApiController
    {
        private int defaultPageSize = 300; //50;
        private int minPageSize = 5;
        private int maxPageSize = 300; // 150;
        private LitDbContext db = new LitDbContext();
        [HttpGet]
        [Route("getall")]
        public IQueryable<LitCountryView> getall()
        {
````
- Run Visual Studio 2019 
- Open `Controllers\LitLanguageViewWebApiController.cs`-file of the "Dm04WebApp"-project
````csharp
namespace Dm04WebApp.Controllers {

    [RoutePrefix("litlanguageviewwebapi")]
    public class LitLanguageViewWebApiController: ApiController
    {
        private int defaultPageSize = 50;
        private int minPageSize = 5;
        private int maxPageSize = 150;
        private LitDbContext db = new LitDbContext();
        [HttpGet]
        [Route("getall")]
        public IQueryable<LitLanguageView> getall()
        {
````
- Set `defaultPageSize` and `maxPageSize` to 300
````csharp
namespace Dm04WebApp.Controllers {

    [RoutePrefix("litlanguageviewwebapi")]
    public class LitLanguageViewWebApiController: ApiController
    {
        private int defaultPageSize = 300; // 50;
        private int minPageSize = 5;
        private int maxPageSize = 300; // 150;
        private LitDbContext db = new LitDbContext();
        [HttpGet]
        [Route("getall")]
        public IQueryable<LitLanguageView> getall()
        {
````

### Restart Server side (Dm04WebApp)
- Let's navigate to Dialect (lform)
  - filter by "Country Name"="unit"
  - Open "Modify Item"-dialog for the **English of United State**-row

![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s03.png)

- "Country"-combo shows data as expected
![picture](https://github.com/chempkovsky/CS2ANGULAR/blob/master/img/imgwiki053s06.png)
