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