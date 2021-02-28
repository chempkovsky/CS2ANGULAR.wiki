- Open `AspNetBmSecurity\aspnetchckdbcontext.cs`-file
- Change the default constructor
- instead of
````csharp
        public aspnetchckdbcontext()
          : base("name=DefaultConnection")
        {
        }
````
- it must be
````csharp
        public aspnetchckdbcontext()
          : base("name=AspNetBmConnection")
        {
        }
````
- Add definition In the `connectionStrings` of the Web.config-file of the Dm04WebApp.csproj-project
````xml
  <connectionStrings>
    ...
    <add name="AspNetBmConnection"
         connectionString="Data Source=SRV2016SQL2019;Initial Catalog=MaterialAspNetBitMasks;Persist Security Info=True;User ID=sa;Password=YOUR_PASSWORD"
         providerName="System.Data.SqlClient" />
    ...
  </connectionStrings>
````
- write a small console app with a code
````csharp
            Database.SetInitializer(new DropCreateDatabaseAlways<aspnetchckdbcontext>());
            aspnetchckdbcontext db = new aspnetchckdbcontext();
            db.aspnetdashboardDbSet.FirstOrDefault();
            MessageBox.Show("The database was successfully created.", "Done", MessageBoxButton.OK, MessageBoxImage.Information);
            Database.SetInitializer(new CreateDatabaseIfNotExists<aspnetchckdbcontext>());
````
It will create new database on the server.
