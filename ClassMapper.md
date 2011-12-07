Out of the box, Dapper Extensions has a default ClassMapper (AutoClassMapper) that handles the population of POCOs.  You can easily change the behavior of Dapper Extensions, by supplying your own implementation of ClassMapper.

### Pluralized Table Names
The AutoClassMapper assumes that your database table names are singular (Ex: Car table instead of Cars). Since it is such a common request, we have included a ClassMapper (PluralizedAutoClassMapper) that will pluralize any references to table names.  To configure Dapper Extensions with the PluralizedAutoClassMapper, simply include the following code at startup:

```
DapperExtensions.DapperExtensions.DefaultMapper = typeof(PlurizedAutoClassMapper<>);
```