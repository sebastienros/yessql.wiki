# Tutorial

<a name="art-01"></a>
## Presentation
The purpose the this tutorial is to understand how to save some custom objects to the documents store, create some indexes and execute some queries. This assumes you have some good knowledge of C# and are familiar with document databases concepts.

The full source of the tutorial can be found in the source code in the samples directory.

<a name="art-02"></a>
## Model
The model which will be used during this tutorial is made of a single class `BlogPost`. Here is the complete class:

    public class BlogPost
    {
        public string Title { get; set; }
        public string Author { get; set; }
        public string Content { get; set; }
        public DateTime PublishedUtc { get; set; }
        public string[] Tags { get; set; }
    }

This class contains different content types in order to demonstrate that we don't have to care about them during the modeling process. There is no constraint on them. As a document, it's a root aggregate, which means any related object will be persisted as only one document. In **YesSql** a document will be materialized as a single database record in the `Document` table.

<a name="art-03"></a>
## Configuring the store
A store is just a simple relational database instance. It can be any type of SQL database, as long as NHibernate supports it. The tutorial will use Microsoft Sql Ce 4.0 but you can switch it to anyone you want.

A store is represented by the `Store` class. An instance of `Store` should be unique per application, a singleton. This is a common practice in database management. If you have ever used NHibernate or Entity Framework the you will find it familiar. It depends on each application to define what strategy is used to access this singleton (DI, static accessor, ...). This tutorial is based on single method call, which means it won't deal with this particular aspect.

    var store = new Store().Configure(MsSqlCeConfiguration.MsSqlCe40.ConnectionString("Data Source=Store.sdf"));

In this example the store is initialized using a connection string to a local Sql Ce database named `Store.sdf`.

## Persisting a document
The store will behave as a factory for database transactions. In YesSql they are called __sessions__. This is the same terminology as in NHibernate.

    // creating a blog post
    var post = new BlogPost
    {
        Title = "Hello YesSql",
        Author = "Bill",
        Content = "Hello",
        PublishedUtc = DateTime.UtcNow,
        Tags = new[] {"Hello", "YesSql"}
    };

    // saving the post to the database
    using(var session = store.CreateSession())
    {
        session.Save(post);
        session.Commit();
    }

A call to `session.Commit()` is mandatory in order to commit the transaction. Otherwise the changes would not be taken into account. This is a key principle in YesSql to provide transaction commits.

## Loading a document 
Now that a document has been saved in the store, we might need to retrieve it. It can be done in various ways which will all be explored, but the simplest one is to load a document by its type only.

    // loading a single blog post
    using(var session = store.CreateSession())
    {
        var p = session.QueryDocument<BlogPost>(query => query.FirstOrDefault());
        Console.WriteLine(p.Title); // > Hello YesSql
    }

Using the `QueryDocument` method doesn't give access to the inner properties of the documents themselves, which is a major limitations for most real scenarios. To do such queries, you will need to create some dedicated indexes.

## Querying documents
In YesSql queries are executed on materialized views called indexes. There are two types of indexes:

* Mapped indexes, to do elementary queries on document properties
* Reduced indexes, for grouping and doing queries on aggregated property values

### Creating a mapped index 
A mapped index is represented as a class inheriting from `HasDocumentIndex`. Here is an example which will store the `Author` property of the `BlogPost` class.

    public class BlogPostByAuthor : HasDocumentIndex
    {
        public virtual string Author { get; set; }
        
        public override void Describe(DescribeContext context)
        {
            // for each BlogPost, create a BlogPostByAuthor index
            context.For<BlogPost, BlogPostByAuthor>().Index(
                map: blogPosts => blogPosts.Select(
                    p => new BlogPostByAuthor {Author = p.Author})
                );
        }
    }

First, this class has a property `Author` which will be the author of the blog post. Then there is a `Describe` method which is used to create an index entry for each `BlogPost` instance passed to it. Those entries will be save in the database as records with an identifier, a foreign key to the `Document` table and an `Author` column. 

In order to have this index be used whenever a `BlogPost` is created, updated or delete, it needs to be registered with the store like this:

    store.RegisterIndexes<BlogPostByAuthor>();

### Using the map index to query documents

Queries are executed directly on the map index. You can use either `QueryIndex<TIndex>()` to query the index itself, or `QueryByMappedIndex<TIndex, TResult>()` on an `ISession` instance to retrieve the associated documents.

    // loading blog posts by author
    using (var session = store.CreateSession())
    {
        var ps = session.QueryByMappedIndex<BlogPostByAuthor, BlogPost>(
            query => query.Where(x => x.Author.StartsWith("B"))
        );
    
        foreach (var p in ps)
        {
            Console.WriteLine(p.Author); // > Bill
        }
    }

This example demonstrates how to use the index to query `BlogPost` by their `Author` property.

## Using map/reduce indexes
### Creating a map/reduce index 
### Using the map/reduce index to query documents 
