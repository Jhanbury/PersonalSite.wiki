## Project Structure

### Clean Architecture
Following some research into the clean architecture principles, I wanted to incorporate this into my personal site.
Clean Architecture focuses on the concept that the use cases and domain entities of the system should be at the core of the system. What this basically means is that the old architectures commonly used were database-centric applications.
Everything was dependent on the database and in turn whatever technology, ORM, etc that was needed to communicate with that specific database.

With Clean Architecture, we move to a domain-centric system with the core business use cases and models at the center. The dependencies to external systems and data stores are pushed to the outer layers of the system. The database related methods for Crud operations re abstracted away by using some common patterns such as the repository pattern. By exposing the interfaces from the domain layer to the database layer we now make the database project dependent on our core business project

#### Why is this a good thing?
By pushing external dependencies to the outer layers of the system we allow the system to become more extensible and flexible to change. 

## Repository Pattern

The API will use the Generic repository pattern to avoid the duplication of common CRUD actions.

The Repository Pattern will also take in a Type for the primary key.

This extends the pattern to allow keys of various types such as Guids, ints and strings.



    public interface IRepository<TEntity,TPrimaryKey>
    {
        TEntity Get(TPrimaryKey key)
    }

    public class Repository<TEntity,TPrimaryKey> : IRepository<TEntity,TPrimaryKey>
    {
        public TEntity Get(TPrimaryKey key)
        {
            return DBContext.DbSet<TEntity>.Find(key);
        }
    }

    public class ProjectRepository : Repository<Project,int>, IProjectRepository
    {
        
    }


## Dependency Injection
Todo