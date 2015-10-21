#### Automatic generation via a T4 template
Entity generation can be easily performed by installing the NuGet package ``Dapper.FastCrud.ModelGenerator`` and by creating  your own (``*Config.tt``) files that use the generic template provided in this package. Use the sample config template for inspiration. Do not modify the ``GenericModelGenerator.tt`` as that will prevent future upgrades via NuGet. For this approach, you'll need a LocalDb or an MsSql server that contains the schema. 
By default the script looks into the ``app.config`` file for a connection string, but I would strongly advise creating a separate ``.config`` file and adjusting your ``*Config.tt`` accordingly.
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <connectionStrings>
    <add name="EntityGeneration" providerName="System.Data.SqlClient" connectionString="Data Source=(LocalDb)\v11.0;AttachDbFilename=|DataDirectory|\TestDatabase.mdf;Initial Catalog=TestDatabase;Integrated Security=True" />
  </connectionStrings>
</configuration>
```
When this is all done, open up the ``*Config.tt`` file and save it. Alternatively right click on the file and click on ``Run Custom Tool``. Your entities will be generated.

#### Runtime registration
You don't have to use the T4 template or the attributes to describe your entity. You can register the entities at runtime.
```
    OrmConfiguration.RegisterEntity<Building>()
        .SetTableName("Buildings")
        .SetProperty(building => buildingRenovationDate)
        .SetProperty(building => building.BuildingId,
             prop => prop.SetPrimaryKey().SetDatabaseGenerated())
        .SetProperty(building => building.Name);

```

Or, if you want the library to give you a hand:
```
GetDefaultEntityMapping<TEntity>()
    OrmConfiguration.GetDefaultEntityMapping<Building>()
        .SetTableName("Buildings")
        .SetProperty(building => building.BuildingId,
             prop => prop.SetPrimaryKey().SetDatabaseGenerated())

```
The default auto-mapping already contains the registrations for the simple typed properties.

