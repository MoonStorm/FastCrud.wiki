Test

As you've noticed in the previous examples, a number of options are immediately available for tweaking the statement. Their availability varies by type of operation.

WithTimeout() - Note: the default timeout can be set instead via OrmConfiguration.DefaultSqlStatementOptions
AttachToTransaction()
WithEntityMappingOverride()
Top()
OrderBy()
Skip()
StreamResults()
Where()
WithParameters()
e.g.:

dbConnection.Insert(entityToInsert, statement =>statement    
  .AttachToTransaction(dbTransaction)
  .WithTimeout(TimeSpan.FromSeconds(10)));
For more information, please check the following sections: - Installation - Entity registration - Multiple mappings - SQL statements and clauses - Default library conventions - JOINs
 Add a custom footer
 Pages 9
Find a Page…
Home
Default library conventions
Entity registration
Installation
JOINs
Multiple mappings
Release Notes
SQL statements and clauses
Tests and benchmarks
 Add a custom sidebar
Clone this wiki locally
