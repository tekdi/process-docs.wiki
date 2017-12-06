The Entity-Relationships-Actions is a simple yet effective tool to create mental models of the entities in code. On a high level the EAR helps map out the code in the following way

## Entities
The entities map to the models or table classes. Two types of entities usually exist - primary entities and weak entities. A weak entity is an entity that must defined by a foreign key relationship with another entity as it cannot be uniquely identified by its own attributes alone. Eg: An order item is a weak entity linked to the primary order entity.

## Relationships
Relationships map to the cross-references or foreign keys between entities. Depending on the case the relationships may be one-one, one-many or many-one. Further to the above example, an order > order item is a one-many relationship.

## Actions
The actions help describe the lifecycle of an entity. Multiple actions may be performed on an entity, right from creation, manipulation to deletion. Mapping the actions helps identify the class methods that will be coded for any entity. Continuing on the above example, the order entity may have actions/methods like `create` `changestatus` etc