## System.InvalidOperationException HResult=0x80131509

This problem is more generic, like in EF 2.x some code was evaluated at the client but there was no feedback about this.
In EF 3 that same code will throw exception.

See also these links:
- https://go.microsoft.com/fwlink/?linkid=2101433 for more detailed information
- https://stackoverflow.com/questions/58092869/ef-core-2-2-linq-query-not-working-in-ef-core-3-0
- https://stackoverflow.com/questions/64377955/linq-to-database-how-to-group-entities-properly-and-groupby-limitations

