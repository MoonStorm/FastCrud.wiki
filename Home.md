#### Cheat sheet

    - using Dapper.FastCrud
    - OrmConfiguration.DefaultDialect=  
              SqlDialect.MsSql | MySql | SqLite | PostgreSql
    - dbConnection.Insert(newEntity);
    - dbConnection.Get()
    - dbConnection.Get(new Entity() {Id = 10});
    - dbConnection.Update(updatedEntity);
    - dbConnection.Delete(entity)
    - dbConnection.Count()
    - dbConnection.Find<Entity>(
        whereClause:$"{nameof(Entity.FirstName):C}=@FirstNameParam",
        orderClause:$"{nameof(Entity.LastName):C} DESC",
        skipRowsCount:10,
        limitRowsCount:20,
        queryParameters: new {FirstNameParam: "John"});


- [[Entity Registration|Entity Registration]]
- [[Installation|Installation]]
- [[Multiple Mappings|Multiple Mappings]]
- [[SQL statements and clauses|SQL statements and clauses]]
- [[Default library conventions (BETA ONLY)|Default library conventions (BETA ONLY)]]
- [[JOINs|JOINs]]