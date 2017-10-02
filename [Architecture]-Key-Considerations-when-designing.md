Treat this document as a guide cum thumb-rule for better software architecture. The intention is to solve a fair amount of design issues through a systematic approach to design. The remaining is of course upto the architect's creativity and experience :)

## Identifying the right problem
It will all start with defining the right problem. Analyse the available use cases and come up with a correct definition of the problem that will be solved by the solution. Several times, the architecture can go bad since we did not identify the problem correctly. 

## Scaling & Performance
This is a no brainer really. Make sure that whatever architecture you decide - it scales and is performant. This includes, but not limited to
- Choosing the right database schema and field types
- Don't plan for complex queries. Anticipate data retrieval and reporting needs, and design the data in an efficient manner
- Based on the retrieval patterns identify column indexes. Make use of unique, composite indexes as necessary. Also note that adding indexes increases INSERT times, so important to not go overboard on these. 
  - A thumb rule is to add indexes on cross referenced data (foreign key columns)
  - Know that composite indexes are used [left to right](http://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys)
- Encourage developers to actually do performance tests to get an idea of how their code scales
- Gain an understanding of the line between code performance and DB performance. It's easier to scale code by putting the same code into multiple servers. Scaling databases is a different challenge
- Gain an understanding of the characteristics of various types of databases. 
  - MySQL / Postgres are relational databases. Understand indexing and other things that affect and improve performance.
  - Mongo is a NoSQL document database (No joins), offers better querying capabilities than 
  - Redis is more of a in-memory key value store
  - Cassandra is a key-value store but scales massively. Suited for write heavy loads
- Gain an understanding of how these webservers and database servers work and scale. 

## Entity - Relations - Transitions
This is an important thought process. When evolving the design, start by identifying all entities and the attributes for each entity. Pay close attention to sub-entities if any. 
> An example is to treat order and order items as separate entities. However each item is linked to exactly one order.

Next, identify the relations between the entities. At this point, make sure any data retrieval complexity is addressed. Factor in any ACL decisions at this point. 

The final step would be to identify the transitions of the entities, and also the transition of related entities if any.
> A transition could be a simple state transition like a job going from New > In Progress > Complete or something complicated like dealing with partial order completion. 
> Another example would be that of an LMS, where the tracking states of a lesson could be _Started_, _Pass_ and _Fail_ , resulting in the status transition of the parent course to an appropriate status.
When designing the transitions, also design validations & ACL if any. Example, an order that is complete may not be moved back to pending state by anyone except an Admin.


## API first approach


## Flexibility


## Abstraction
There's plenty of reads out there which talk about abstraction and why it's good (and bad). However at it's core, abstraction allows us to swap one component of the system with another or use multiple compatible components together. It is a good idea to define an interface when defining an abstraction. Each swappable component is then nothing but an implementation of that interface.
> CPG / Omnipay is a good example where the various actions that can be performed on a payment gateway are abstracted into an interface. The JSocial library is another example. 
> Similarly in case of TJ Reports, each report plugin extends the base model for reports. This too is form of an abstraction.
> The mysql / postgresql adapters in Joomla is another good example of abstraction

Identify places which can benefit from abstraction. This will also help design the entity correctly.

## Additional Reading
- http://soapatterns.org/design_patterns/process_abstraction
- http://serviceorientation.com/serviceorientation/service_abstraction
- http://serviceorientation.com/serviceorientation/service_composability
- http://soapatterns.org/design_patterns/entity_abstraction