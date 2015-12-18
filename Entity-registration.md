You have several options for registering your entities with the library, setting the table name and describing the properties mapped to db columns.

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
The ``app.config`` used by the T4 template can exist in a class library project which is used to hold only the db layer entities.

When this is all done, open up the ``*Config.tt`` file and save it. Alternatively right click on the file and click on ``Run Custom Tool``. Your entities will be generated and decorated with the proper attributes.

Keep in mind that you can have multiple class libraries or even different namespaces inside the same library holding your entities, each with their own ``Config.tt`` file, thus helping you split the database layer based on functionality or on the contrary, can bring under the same roof entities mapped to tables living in different  databases.

#### Registration via attributes
Another option is to use attributes.

```
    /// <summary>
    /// A class which represents the Employee table.
    /// </summary>
	[Table("Employees")]
	public partial class Employee
	{
		[Key]
		[DatabaseGenerated(DatabaseGeneratedOption.Identity)]
		public int UserId { get; set; }
		[Key]
		[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
		public Guid EmployeeId { get; set; }
		[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
		public Guid KeyPass { get; set; }
		public string LastName { get; set; }
		public string FirstName { get; set; }
		[Column("Date")]
		public DateTime BirthDate { get; set; }
		public int? WorkstationId { get; set; }
	}

```
- The ``Table`` attribute specifies the mapping to the db table.
- The ``Column`` attribute maps a property to a different db column name.
- The ``Key`` attribute is used to mark the properties that represent the primary key, and in this particular case, we're dealing with a composite key.
``Update``, ``Get``, ``Delete`` will always use the properties decorated with a ``Key`` attribute to identify the entity the operation is targeting.
- The ``DatabaseGenerated`` attribute is used for marking properties that are bound to identity columns or have a default value. 
An ``Insert`` operation will always exclude properties decorated with a ``DatabaseGenerated`` attribute, but will update the entity with the database generated values on return.
In case you have primary keys that are not database generated, it's your responsibility to set them up prior to calling ``Insert``.

If you wish to use other attributes, you can always override the [[default library conventions|Default library conventions]] used by the library. 

#### Attributes defined on an external metadata class
You can provide additional attributes for your entities in separate metadata classes. 

In the following example, attributes are added in a private class which lives inside a partial class, leaving intact the original class generated for example through a T4 template. Notice the ``MetadataType`` attribute.

```
    [MetadataType(typeof(EmployeeMetadata))]
    public partial class Employee
    {
        private class EmployeeMetadata
        {
            [Column("Id")]
            public object UserId { get; } // just a marker, the type is not important
        }
    }

```

#### Runtime registration
You can also register the entities at runtime. 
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
The default auto-mapping already contains the registrations for the simple typed properties. In many cases you won't even need to set up your entities at all. 

If at any point you're not happy with the way the library deals with the registration of your entities, you can override the [[default library conventions|Default library conventions]].
