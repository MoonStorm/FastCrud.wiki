#### Cheat sheet (BETA)
* using Dapper.FastCrud
* **Insert**:   
    dbConnection.Insert(newEntity);
* **Select by primary key**:   
    dbConnection.Get(new Asset {Id = 10});
* **Select all**:   
    dbConnection.Find();
* **Update by primary key**:   
    dbConnection.Update(updatedEntity);
* **Update all**:   
    dbConnection.BulkUpdate(new Asset {Name = "Unknown"});
* **Update filtered records**:   
    dbConnection.BulkUpdate(new Asset {IsLost = true}, statement =>         
    statement.Where(@"{nameof(Asset.Name)='Unknown'}"));
* **Delete by primary key**:   
    dbConnection.Delete(new Asset {Id = 10});
* **Delete all**:   
    dbConnection.BulkDelete<Asset>();
* **Delete filtered records**:   
    dbConnection.BulkDelete<Asset>(statement =>         
    statement.Where(@"{nameof(Asset.IsLost)=1}"));
* **Count all**:   
    dbConnection.Count();
* **Count filtered records**:
    dbConnection.Count(statement => statement  
                .Where(@"{nameof(Asset.Name):C}=@AssetNameParam")  
                .WithParameters(new {AssetNameParam=assetName}));
* **Find**: 
    dbConnection.Find<Entity>(statement => statement  
                .Where($"{nameof(Entity.FirstName):C}=@FirstNameParam")  
                .OrderBy($"{nameof(Entity.LastName):C} DESC")  
                .Skip(10)  
                .Top(20)  
                .WithParameter(new {FirstNameParam: "John"});


***


- [[Entity registration|Entity registration]]
- [[Installation|Installation]]
- [[Multiple mappings|Multiple mappings]]
- [[SQL statements and clauses|SQL statements and clauses]]
- [[Default library conventions (BETA ONLY)|Default library conventions (BETA ONLY)]]
- [[JOINs|JOINs]]