The library exposes various methods for constructing raw SQL statements and clauses by using your database mapped entities.

## FstCrud's format specifiers

In the context of an entity type, the following formatter specifiers can be used in a formattable string:
 - ``P`` general SQL parameter
   - Argument type: string
   - Usage example: 
            ``{nameof(params.EmployeeName):P}`` results in ``@EmployeeName`` under SQL Server.

 - ``I`` general delimited identifier
   - Argument type: string
   - Usage example: 
            ``{"identifier":I}`` results in ``[identifier]`` under SQL Server.

 - ``T`` delimited table name or alias of an entity
   - Argument type: string|Type
   - Usage example: ``{typeof(Workstation):T}`` or ``{nameof(Workstation):T}`` may result in 
     - ``[Workstations]`` as the table mapped to the type ``Workstation``, if the type is that of the current entity or any other un-aliased entity already known in the statement through a JOIN statement.
     - ``[ws]`` if that's how the entity type is known in the statement (either as an aliased main entity or joined entity)

  - ``C`` a column in the scope of the entity being used
    - argument type: string
    - usage example: ``{nameof(Building.Name}:C`` results in ``[BuildingName]`` under SQL Server, if that is the column name mapped to the ``Name`` property.
    - This notation can be used in simple scenarios in WHERE clauses, when running a query under a single main entity.

  - ``TC`` a fully qualified column, which is a combination of T and C described earlier, with limited usage
    - Argument type: string
    - Usage example: ``{nameof(Building.Name):TC}`` may result in 
      - ``[Building].[Name]`` if the type is that of the un-aliased current entity.
    - This notation can only be used to target the main entity so it becomes fairly useless when multiple entities join the query.
  
  - ``of <alias|entity>:TC`` or the shorthand ``of <alias|entity>`` a fully qualified column in the context of multiple entities
    - Argument type: string
    - Usage example: ``{nameof(Building.Name):of bldg}`` results in ``[bldg].[Name]`` where ``bldg`` is the alias of ``Building`` in the statement.
    - This notation ensures that no clashes can occur between the entities present in a statement and is the recommended way of referencing columns. Always remember to alias all your entities in the statement with calls to ``statementOptions => statementOptions.WithAlias`` for the main entity and ``join=>join.WithAlias`` for all the other entities participating in the statement. You can then reference these aliases in all the SQL clauses.
  
## Standalone formatter
The FastCrud formatter can be accessed on its own via ``Sql.Format<Entity>``:

```c#
var rawSqlQuery = Sql.Format<Person>(
        $@" SELECT {nameof(Person.FirstName):C}
            FROM {nameof(Person):T}
            WHERE {nameof(Person.LastName):C} = {nameof(params.lastNameSearchParam):P}");
```
Through the generic argument ``Person`` in the example above, we have set up the context of the main entity to ``Person``, allowing for the ``C`` specifiers to resolve correctly. There is no need to use delimiters and you can stop worrying about mismatched table or column names. 

When it comes to formattable strings (the ones generated via ``$""``), always keep in mind that they only stay in that form if directly assigned to the ``FormattableString`` type. They have to be passed in this form to the FastCrud's formatter, however nothing is stopping us from combining them, may that be for a very complex WHERE clause or a subquery. 
```c#
// do not use 'var' as that will resolve the formattable strings
FormattableString firstNameQuery = $"{nameof(Person.FirstName):C} = {nameof(params.firstNameSearchParam):P}"; 
FormattableString lastNameQuery = $"{nameof(Person.LastName):C} = {nameof(params.lastNameSearchParam):P}"; 

dbConnection.Find<Person>(statement => statement.Where($"{firstNameQuery} AND {lastNameQuery}"));
or
Sql.Format<Person>($"{firstNameQuery} AND {lastNameQuery}");
```

## SQL Formattables
As a last resort, a number of "formattables" are also provided to be used anywhere, from the FastCrud's statement formatter, FastCrud's standalone formatter to any other formatter:
- ``Sql.Parameter(parameterName)``
  - When used with a FastCrud formatter, it defaults to the "P" specifier (e.g. @Param).
  - When used with any other formatter, it defaults to the raw parameter name, but the "P" specifier is still available in this mode.
- ``Sql.Identifier(identifierName)``
  - When used with a FastCrud formatter, it defaults to the "I" specifier (e.g. [Identifier]).
  - When used with any other formatter, it defaults to the raw identifier but the "I" specifier is still available in this mode.
  - Do not use this method for table or column names.
- ``Sql.Entity<TEntity>(optionalAlias)``
  - When used with a FastCrud's formatter, it has no default but responds to the "T" specifier for table or alias.
  - When used with any other formatter, it defaults to the raw alias (if provided) or the table name associated with the entity but the "T" specifier is still available in this mode as well.
- ``Sql.Entity<TEntity>(entity => entity.prop, optionalAlias)``
  - When used with a FastCrud's formatter, it has no default but responds to 
    - the "T" specifier for table or alias or
    - the "C" specifier for the single column name or
    - the "TC" specifier for a fully qualified SQL column, using either the alias if provided or the table name
  - When used with any other formatter, it defaults to the raw column name associated with the provided property but the "C", "T" and "TC" specifiers still work in this mode as well.

These formattables can be used either inside FactCrud (in subqueries for example), or even outside FastCrud to create your own custom standalone queries that can be used with whatever library you want to access your data source with. 

In a standalone query, outside of FastCrud's contexts, you obviously can't reference an alias that you've defined somewhere in the statement with the ``of alias`` specifier, however the other ones are still available to you:
```c#
var standaloneQuery = FormattableString.Invariant($@"... WHERE {Sql.Entity<User>(user => user.Id):TC} IN 
  (
    SELECT {Sql.Entity<User>(user => user.Id, "u"):TC}
    FROM {Sql.Entity<User>():T} AS {Sql.Identifier("u")}
    JOIN {Sql.Entity<Role>():T} AS {Sql.Identifier("r")} 
       ON {Sql.Entity<User>(user => user.Id, "u"):TC} = {Sql.Entity<Role>(role => role.UserId, "r"):TC}
    WHERE {Sql.Entity<Role>(role=>role.RoleId, "r"):TC} = {Sql.Parameter(nameof(params.RoleId)}
  )
");
```
Indeed the code becomes more verbose and harder to read in this scenario, however you're still benefiting from the table and column mapping, and a tiny bit from the database conventions.



