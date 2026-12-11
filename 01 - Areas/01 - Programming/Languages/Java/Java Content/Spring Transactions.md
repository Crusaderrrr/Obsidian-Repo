In order to enable transactions we need to wire those 5 elements first:

1. `@EnableTransactionManagement` - turns on the code that reads @Transactional. Boot does it itself. 
2. **DataSource** - connection pool. Gives database connections.
3. **EntityManagerFactory** - JPA setup. Makes EntityManager, maps entity to table. Only needed for JPA, not [[Spring Data JPA|JDBC]]
4. **PlatformTransactionManager** - starts, commits, rolls back. JPA use *JpaTransactionManager*. Plain JDBC use *DataSourceTransactionManager*.
5. [[@Transactional]] on method - marks method to run as one unit. Must be called from another bean.

This is needed in case if we need to manage transactions for many databases or from different managers, like in dfrcs we have two dbs and two different managers: JPA and JDBC, which are handled differently and each has a different connection pool, therefore each pool manages its own transaction, even if two pools are used in the same workflow. 