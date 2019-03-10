## Index
* Asynchronous Operations
* Caching
* Connection Persistency
* Expression Trees
* Field Mapping
* Inline Hints
* Multi-Resultset Query
* Operations (native ORM)
* Statement Building
* Tracing
* Transaction
* Type Mapping

#### Asynchronous Operations

DbConnection:	
	
	using (var connection = new SqlConnection(@"Server=.;Database=Northwind;Integrated Security=SSPI;").EnsureOpen())
	{
		// Call the methods
		var result = connection.QueryAsync<Customer>(c => c.Id == 10045);
		
		// Do more logics here
		...
		
		// Extract the result here
		var customers = result.Result;
		
		// Process each customer
		customers.ToList().ForEach(customer =>
		{
			// Process each customer here
			connection.Update<Customer>(customer);
		});
	}

DbRepository:

	using (var connection = new DbRepository<SqlConnection>(@"Server=.;Database=Northwind;Integrated Security=SSPI;").EnsureOpen())
	{
		// Call the methods
		var result = connection.QueryAsync<Customer>(c => c.Id == 10045);
		
		// Do more logics here
		...
		
		// Extract the result here via 'Extract' method
		var customers = result.Result.Extract();
		
		// Process each customer
		customers.ToList().ForEach(customer =>
		{
			// Process each customer here
			repository.Update<Customer>(customer);
		});
	}
	
BaseRepository:
	
	public class CustomerRepository : BaseRepository<Customer, SqlConnection>
	{
		public CustomerRepository() :
			base(@"Server=.;Database=Northwind;Integrated Security=SSPI;")
		{ }
	}

	using (var repository = new CustomerRepository())
	{
		// Call the methods
		var result = repository.QueryAsync(c => c.Id == 10045);
		
		// Do more logics here
		...
		
		// Extract the result here via 'Extract' method
		var customers = result.Result.Extract();
		
		// Process each customer
		customers.ToList().ForEach(customer =>
		{
			// Process each customer here
			repository.Update(customer);
		});
	}


