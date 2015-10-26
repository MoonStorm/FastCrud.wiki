The library exposes various methods for constructing raw SQL statements and clauses by using your database mapped entities.

## The embedded SQL formatter in the context of a single entity (BETA ONLY)

In the context of a single entity, the following formatter specifiers can be used:
- T: the delimited table name mapped to the current entity
- C: the delimited column name mapped to a specified property on the current entity
- TC: a combination of the above
- I: general delimited identifier

Here is an example of a query using one of the CRUD methods of this library.
```
dbConnection.Find<Person>(
    whereClause:$"{nameof(Person.FirstName):C}=@FirstNameParam",
    orderClause:$"{nameof(Person.LastName):C} DESC",
    skipRowsCount:10,
    limitRowsCount:20,
    queryParameters: new {FirstNameParam: "John"});
```

The formatter can be used on its own as well:
```
var rawSqlQuery = OrmConfiguration.GetSqlBuilder<Person>().Format(
        $@" SELECT {nameof(Person.FirstName):C}
            FROM {nameof(Person):T}
            WHERE {nameof(Person.LastName):C} = 'Smith'");
```

There is no need to use delimiters and you can stop worrying about mismatched table or column names. 

## Referencing other entities (BETA ONLY)

When you need to reference other entities in the context of your main entity, things are becoming slightly more complex.

```
dbConnection.Find<Person>(
  $@"{nameof(Person.BuildingId):C} IN 
     (SELECT {Sql.Column<Building>(nameof(Building.Id))} FROM {Sql.Table<Building>()})");
```
In the example above, we've combined the SQL format specifiers with calls to static methods attached to ``Sql``, which  is exposing a subset of the full SQL builder. Nothing is stopping you from using ``Sql`` exclusively, even for the table name or columns names of the main entity, but it's much easier to use the format specifier as much as possible.

## Full Sql builder

All the methods above are simply helper methods which will eventually hit the full Sql builder. You can get access to it via ``OrmConfiguration.GetSqlBuilder<TEntity>``.
