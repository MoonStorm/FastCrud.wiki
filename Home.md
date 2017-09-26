## Table of Contents
+ [Usage](#usage)
+ [Inserting](#inserting)
+ [Select](#select)
+ [Update](#update)
+ [Delete](#delete)
+ [Count](#count)
+ [Async](#async)
+ [More Info](#moreinfo)


<a name="usage"/>

### Usage
```c#
using Dapper.FastCrud
OrmConfiguration.DefaultDialect = SqlDialect.MsSql|MySql|SqLite|PostgreSql
```
<a name="inserting"/>

### Insert

```c#
dbConnection.Insert(newEntity);  
```

``newEntity`` will have its properties partially updated with the db generated values on return  

<a name="select"/>

### Select

##### Select by primary key(s)

```c#
dbConnection.Get(new Asset {Id = 10});
```

##### Select All
```c#
dbConnection.Find<Entity>();
```
##### Select record set
```c#
    dbConnection.Find<Entity>(statement => statement  
                .Where($"{nameof(Entity.FirstName):C}=@FirstNameParam")  
                .OrderBy($"{nameof(Entity.LastName):C} DESC")  
                .Skip(10)  
                .Top(20)  
                .WithParameters(new {FirstNameParam = "John"});
```
**:C** is a string formatter, refer to [[SQL statements and clauses|SQL statements and clauses]] for available formatters.

<a name="update"/>

### Update

##### Update by primary key(s)

```c#    
dbConnection.Update(updatedEntity);   
```

``updatedEntity`` will have its properties partially updated with the db generated values on return  

##### Update all
```c#
dbConnection.BulkUpdate(new Asset {Name = "Unknown"});
```    

##### Update record set
```c#
dbConnection.BulkUpdate(new Asset {IsLost = true}, statement => statement  
      .Where($"{nameof(Asset.Name):C}='Unknown'"));
```      

<a name="delete" />

### Delete 

##### Delete by primary key(s)
```c#
dbConnection.Delete(new Asset {Id = 10});
```    
##### Delete all
```c#
dbConnection.BulkDelete<Entity>();
```    

##### Delete record set
```c#
    dbConnection.BulkDelete<Asset>(statement => statement  
      .Where($"{nameof(Asset.IsLost):C}=1"));
```      
<a name="count" />

### Count

##### Count all
```c#
    dbConnection.Count<Entity>();
```    

##### Count record set
```c#
    dbConnection.Count<Asset>(statement => statement  
                .Where($"{nameof(Asset.Name):C}=@AssetNameParam")  
                .WithParameters(new {AssetNameParam=assetName}));
```

<a name="async" />

### Async
Async methods have an identical usage

***
<a name="options" />

### Options

As you've noticed in the previous examples, a number of options are immediately available for tweaking the statement. Their availability varies by type of operation.
* WithTimeout() - Note: the default timeout can be set instead via OrmConfiguration.DefaultSqlStatementOptions 
* AttachToTransaction()
* WithEntityMappingOverride()
* Top()
* OrderBy()
* Skip()
* StreamResults()
* Where()
* WithParameters()

e.g.:
```
dbConnection.Insert(entityToInsert, statement =>statement    
  .AttachToTransaction(dbTransaction)
  .WithTimeout(TimeSpan.FromSeconds(10)));
```

***
<a name="moreinfo" />
For more information, please check the following sections:
- [[Installation|Installation]]
- [[Entity registration|Entity registration]]
- [[Multiple mappings|Multiple mappings]]
- [[SQL statements and clauses|SQL statements and clauses]]
- [[Default library conventions|Default library conventions]]
- [[JOINs|JOINs]]