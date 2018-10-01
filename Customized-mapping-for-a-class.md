Using the built in ClassMapper, you can customize the mapping for a specific entity. 
## Example
```C#
public class MyModelMapper : AutoClassMapper<MyModel>
{
    public MyModelMapper()
    {

        //use different table name
        Table("table_name");

        //use a custom schema
        Schema("not_dbo_schema"); 

        //have a custom primary key
        Map(x => x.ThePrimaryKey).Key(KeyType.Assigned);

        //Use a different name property from database column
        Map(x=> x.Foo).Column("Bar");

        //Ignore this property entirely
        Map(x=> x.SecretDataMan).Ignore();

        //optional, map all other columns
        AutoMap();
    }
}
```
## Scanning for Custom Mappers
By default Dapper-Extensions will scan the assembly containing it's assembly for any custom class mappings. 
You can override this behaviour by passing it an assembly to scan.
You can use SetMappingAssemblies to register a list of assemblies to scan:
```C#
DapperExtensions.SetMappingAssemblies(new[] { typeof(MyCustomClassMapper).Assembly });
```
or 
```C#
DapperAsyncExtensions.SetMappingAssemblies(new[] { typeof(MyCustomClassMapper).Assembly });
```
if you are using async implementations. 