## Table of Contents
+ [Auto T4 template](#autot4)
+ [Attribute Registration](#attributeregistration)
+ [Fluent Registration](#fluentregistration)
+ [Common Scenarios](#commonscenarios)


You have several options for registering your entities with the library, setting the table name and describing the properties mapped to db columns.

<a name="autot4"/>

#### Automatic generation via a T4 template from a database schema
Entity generation can be easily performed by installing the NuGet package ``Dapper.FastCrud.ModelGenerator`` and by creating  your own (``*Config.tt``) files that use the generic template provided in this package. Use the sample config template for inspiration. Do not modify the ``GenericModelGenerator.tt`` as that will prevent future upgrades via NuGet. For this approach, you'll need a LocalDb or an MsSql server that contains the schema. 
By default the script looks into the ``app.config`` file for a connection string, but I would strongly advise creating a separate ``.config`` file and adjusting your ``*Config.tt`` accordingly. 

For example, let's assume we want a class library project to hold our db entities.   

- Create a new class library project
- Install the ``Dapper.FastCrud.ModelGenerator`` package into your project. That will create a folder named ``Models``, containing a ``GenericModelGenerator.tt`` file and a ``SampleModelGeneratorConfig.tt`` file.
- Make a copy of the ``SampleModelGeneratorConfig.tt`` config file. Rename it as you wish. Let's say we've named it ``MyModelGeneratorConfig.tt`` and we've placed it in the same location as the sample config file. Make sure that the  copied file has ``BuildAction`` set to ``None`` and ``CustomTool`` set to  ``TextTemplatingFileGenerator`` in the properties of that file.    
- Remove the ``TextTemplatingFileGenerator`` value of the ``Custom Tool`` property for the ``SampleModelGeneratorConfig.tt`` file. That is just a sample and we don't want for it to be active.    
- Add a new ``Application Configuration File`` inside the ``Models`` folder through the IDE's ``Add New Item``. Let's assume we named it ``MyModels.config``. Open it up and add a new connection string to its ``configuration`` section, same as you'd do in a regular ``app.config`` or ``web.config`` file.  
```xml
    <?xml version="1.0" encoding="utf-8"?>
    <configuration>
        <connectionStrings>
          <add name="EntityGeneration"  
               providerName="System.Data.SqlClient"   
               connectionString="Data Source=LocalDb)\v11.0;AttachDbFilename=|DataDirectory|\TestDatabase.mdf;Initial Catalog=TestDatabase;Integrated Security=True" />
        </connectionStrings>
    </configuration>
```
- Adjust the parameters inside the ``MyModelGeneratorConfig.tt`` file:
```c#
...
    ConnectionStringName = "EntityGeneration"; // if only one conn string is present in the .config file, this can also be blank
    ConfigPath = @"MyModels.config"; // relative path
...
```
- Save the ``MyModelGeneratorConfig.tt`` file. This action will trigger the generation of the entities. A new file ``MyModelGeneratorConfig.cs`` will be automatically created and linked to the ``.tt`` file. Errors are also reported here. Another way to trigger the same action would be by right clicking on the file and selecting ``Run Custom Tool``. 
- You should never modify manually the cs file generated. In case you've made changes to the database design, just re-run the entity generation and then use a refactoring tool of you choice to fix the rest of your code. If ``FastCrud`` was used correctly throughout, you'll encounter compilation errors rather than running into nasty issues at runtime.

Keep in mind that you can have multiple class libraries or even different namespaces inside the same library holding your entities, each with their own ``Config.tt`` file, thus helping you split the database layer based on functionality or on the contrary, can bring under the same roof entities mapped to tables living in different  databases.

<a name="attributeregistration"/>

#### Registration via attributes
Another option is to manually apply attributes on your existing classes. 

```c#
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

    /// <summary>
    /// A class which represents the Employee table.
    /// </summary>
	[Table("Employees")]
	public partial class Employee
	{
		[Key]
		[DatabaseGenerated(DatabaseGeneratedOption.Identity)]
		public virtual int UserId { get; set; }
		[Key]
		[DatabaseGenerated(DatabaseGeneratedOption.Identity)]
		public virtual Guid EmployeeId { get; set; }
		[Dapper.FastCrud.DatabaseGeneratedDefaultValue]
		public virtual Guid KeyPass { get; set; }
		public virtual string LastName { get; set; }
		public virtual string FirstName { get; set; }
		public virtual DateTime BirthDate { get; set; }
		public virtual long? WorkstationId { get; set; }
		[DatabaseGenerated(DatabaseGeneratedOption.Computed)]
		public virtual string FullName { get; set; }
		[NotMappedAttribute]
		public int IgnoreMe { get;set; }
	}
```
- The ``Table`` attribute specifies the mapping to the db table.
- The ``Column`` attribute maps a property to a different db column name.
- The ``Key`` attribute is used to mark the properties that represent the primary key, and in this particular case, we're dealing with a composite key.
``Update``, ``Get``, ``Delete`` will always use the properties decorated with a ``Key`` attribute to identify the entity the operation is targeting.
- The ``DatabaseGenerated`` attribute is used for marking properties that are bound to identity columns or have a value generated by the database.  

A breaking change was introduced for database generated values in version 2.3.0. Here are the effects on the property values, pre and post 2.3.0.
###### Pre 2.3.0
|                                                      |INSERT |Post - INSERT|UPDATE | Post - UPDATE |
|------------------------------------------------------|-------|-----------|-------|-------------|
| regular mapped property                              |used   |ignored    |used   | ignored     |
| DatabaseGenerated (DatabaseGeneratedOption.Identity) |ignored|updated    |ignored| ignored     |
| DatabaseGenerated (DatabaseGeneratedOption.Computed) |ignored|updated    |:heavy_exclamation_mark:used|:heavy_exclamation_mark:ignored|

###### Post 2.3.0
The breaking change was introduced in order to align the logic behind the ``DatabaseGenerated`` attribute with its [MSDN definition](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.schema.databasegeneratedoption(v=vs.110).aspx) and for supporting computed columns.  

Originally, default database assigned values were handled by ``DatabaseGeneratedOption.Computed``. Since this option is now being used by computed columns, a new custom attribute ``Dapper.FastCrud.DatabaseGeneratedDefaultValue`` had to be introduced in order to mark the properties that receive a default value from the database on INSERT. A flag can now be set in the 2.3.x T4 template to enable the decoration of properties with this new attribute.  

|                                                     | INSERT  | Post-INSERT | UPDATE  | Post-UPDATE  |
|-----------------------------------------------------|---------|-------------|---------|--------------|
| regular mapped property                             | used    | ignored     | used    | ignored      |
| DatabaseGenerated (DatabaseGeneratedOption.Identity)| ignored | updated     | ignored | ignored      |
| DatabaseGenerated (DatabaseGeneratedOption.Computed)| ignored | updated     | :heavy_exclamation_mark:ignored | :heavy_exclamation_mark:updated      |
| :heavy_exclamation_mark:DatabaseGeneratedDefaultValue | ignored | updated     | used    | ignored      |

It is our recommendation though that the non-identity type default values coming from the database to be ignored, and have these values set directly on the entities prior to their insertion. 

If you used our T4 template and still wish to grab the default values from the database, update the template to version 2.3, set ``IgnoreColumnDefaultValues`` to false in your  template configuration and re-generate your entities. For this scenario you'll also need the ``Dapper.FastCrud`` installed as a NuGet package in the project that contains the template for referencing the custom attribute.

If you want to use other attributes, or change the default behavior, you can always override the [[default library conventions|Default library conventions]] used by the library. 

#### Attributes defined on an external metadata class (IN .NET FRAMEWORK AND .NET STANDARD 2.1 OR LATER)
You can provide additional attributes for your entities in separate metadata classes. 

In the following example, attributes are added in a private class which lives inside a partial class, leaving intact the original one. Notice the ``MetadataType`` attribute.

Employee.cs
```c#
    public partial class Employee
    {
         public int UserId { get; set; }
    }
```

EmployeeMetadata.cs
```c#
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
<a name="fluentregistration"/>

#### Fluent registration
You can also register the entities at runtime. 
```c#
    OrmConfiguration.RegisterEntity<Building>()
        .SetTableName("Buildings")
        .SetProperty(building => buildingRenovationDate)
        .SetProperty(building => building.BuildingId,
             prop => prop.SetPrimaryKey().SetDatabaseGenerated(DatabaseGeneratedOption.Identity))
        .SetProperty(building => building.Name);

```

Or, if you want the library to give you a hand:
```c#
    OrmConfiguration.GetDefaultEntityMapping<TEntity>();
    OrmConfiguration.GetDefaultEntityMapping<Building>()
        .SetTableName("Buildings")
        .SetProperty(building => building.BuildingId,
             prop => prop.SetPrimaryKey().SetDatabaseGenerated(DatabaseGeneratedOption.Identity));
```

To Register a Parent Child relationship
```c#
   OrmConfiguration.GetDefaultEntityMapping<Building>()
      .SetProperty(building => building.OwnerId, 
         prop => prop.SetChildParentRelationship<Owner>("Owner")); 
```

The default auto-mapping already contains the registrations for the simple typed properties. In many cases you won't even need to set up your entities at all. Don't forget that you can also override the [[default library conventions|Default library conventions]].

<a name="commonscenarios"/>
Here are a few examples for the most common scenarios.

| Database Column       | Fluent Registration                                   |
|-----------------------|-------------------------------------------------------|
| primary key           | SetPrimaryKey()                                       |
| identity column       | SetDatabaseGenerated(DatabaseGeneratedOption.Identity)|
| computed column       | SetDatabaseGenerated(DatabaseGeneratedOption.Computed)|
| different column name | SetDatabaseColumnName(column_name)                    |
| trigger on UPDATE     | RefreshOnUpdates()                                    |
| trigger on INSERT     | RefreshOnInserts()                                    |
| default value         | ExcludeFromInserts().RefreshOnInserts()               |