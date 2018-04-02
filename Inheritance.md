You can choose between 2 strategies which map the inheritance structure of your domain model to different table structures: single table and joined. The table per class strategy, present in the JPA framework, is not supported due to its excessive overhead in queries. Both the strategies allow you to use polymorphic queries.

## Single table
```java
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
```
The single table strategy maps both parent and children entities to the same database table. This approach makes polymorphic queries very efficient and provides the best performance. Anyway, each record uses only a subset of the available columns and sets the rest of them to null. This way **you can't use not null constraints on any column that isn’t shared between all entities**.

## Joined
```java
@Inheritance(strategy = InheritanceType.JOINED)
```
The joined table approach maps both parent and children entities to their own database tables. This sounds similar to the table per class strategy, but this time also the parent class gets mapped to a database table. This table contains columns for all shared entity attributes. The tables of the children are much smaller than in the table per class strategy: they hold only the columns specific for the mapped entity class and the primary keys with the same values as the record in the table of the superclass. All queries requires to join an amount of tables equal to the children number and this overhead makes them slower than the simpler queries generated for the single table strategy.
The joined inheritance strategy is in general the right compromise between performance and maintainability. Therefore, **this is the suggested strategy in case of entity extension**.