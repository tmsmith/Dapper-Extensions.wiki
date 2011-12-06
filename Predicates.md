The predicate system in Dapper Extensions is very simple to use.  In the examples below we will use the following model:

```
public class Person
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```
### Simple Eq Operation

Code
```
using (SqlConnection cn = new SqlConnection(_connectionString))
{
    cn.Open();
    var predicate = Predicates.Field<Person>(f => f.Active, Operator.Eq, true);
    IEnumerable<Person> list = cn.GetList<Person>(predicate);
    cn.Close();
}
```
Generated SQL
```
SELECT 
   [Person].[Id]
 , [Person].[FirstName]
 , [Person].[LastName]
 , [Person].[Active]
 , [Person].[DateCreated] 
FROM [Person]
WHERE ([Person].[Active] = @Activep0)
```

### Compound Predicate (Predicate Group)

Code
```
using (SqlConnection cn = new SqlConnection(_connectionString))
{
    // cn.Open();
    var predicateGroup = new PredicateGroup { Operator = GroupOperator.And, Predicates = new List<IPredicate>() };
    predicateGroup.Predicates.Add(Predicates.Field<Person>(f => f.Active, Operator.Eq, true));
    predicateGroup.Predicates.Add(Predicates.Field<Person>(f => f.LastName, Operator.Like, "Br%"));
    IEnumerable<Person> list = cn.GetList<Person>(predicateGroup);
    // cn.Close();
}
```
Generated SQL
```
SELECT 
   [Person].[Id]
 , [Person].[FirstName]
 , [Person].[LastName]
 , [Person].[Active]
 , [Person].[DateCreated] 
FROM [Person] 
WHERE (([Person].[Active] = @Activep0) 
      AND ([Person].[LastName] LIKE @LastNamep1))
```