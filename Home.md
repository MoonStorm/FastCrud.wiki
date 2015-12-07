#### Cheat sheet (BETA)
* using Dapper.FastCrud
* **Insert**: dbConnection.Insert(newEntity);
* **Select by primary keys**: dbConnection.Get(new Asset {Id = 10});
* **Select all**: dbConnection.Find();
* **Update by primary keys**: dbConnection.Update(updatedEntity);
* **Delete by primary keys**: dbConnection.Delete(new Asset {Id = 10});
* **Count all**: dbConnection.Count();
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