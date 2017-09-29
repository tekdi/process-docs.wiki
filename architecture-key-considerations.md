# Key Considerations when designing
Treat this document as a guide cum thumb-rule for better software architecture. The intention is to solve a fair amount of design issues through a systematic approach to design. The remaining is of course upto the architect's creativity and experience :)

## Identifying the right problem
It will all start with defining the right problem. Analyse the available use cases and come up with a correct definition of the problem that will be solved by the solution. Several times, the architecture can go bad since we did not identify the problem correctly. 

## Scaling & Performance
This is a no brainer really. Make sure that whatever architecture you decide - it scales and is performant. This includes, but not limited to
- Choosing the right database schema and field types
- Don't plan for complex queries. Anticipate data retrieval and reporting needs and design the data in an efficient manner
- Encourage developers to actually do performance tests to get an idea of how their code scales
- Gain an understanding of the line between code performance and DB performance. It's easier to scale code by putting the same code into multiple servers. Scaling databases is a different challenge
- Gain an understanding of the characteristics of various types of databases. 
- - MySQL / Postgres are relational databases. Understand indexing and other things that affect and improve performance.
- - Mongo is a NoSQL document database (No joins), offers better querying capabilities than 
- - Redis is more of a in-memory key value store
- - Cassandra is a key-value store but scales massively. Suited for write heavy loads
- Gain an understanding of how these webservers and database servers work and scale. 

## Entity - Relations - Transitions
This is an important thought process. When evolving the design, start by identifying all entities and the attributes for each entity.


## API first approach
This is a very intersting 




## Flexibility


## Abstraction

