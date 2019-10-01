# Building a .NET Core Console Application with Leettle.Data
This guide provides a sampling of how Leettle.Data provide convenient API to ADO.NET.
All the Leettle.Data API is so simple that you could apply Lettle.Data to your .Net project easily at the end of this guide.

# What you’ll need
* about 5 minutes
* visual studio code or your favorite editor or visual studio
* [.Net Core SDK 1.0](https://dotnet.microsoft.com/download/dotnet-core) or later

I had tested this guide on [ubuntu 18.04](https://ubuntu.com) and [.Net Core SDK 2.2](https://dotnet.microsoft.com/download/linux-package-manager/ubuntu18-04/sdk-2.2.402) for your information.

# Create a console project
Open a command prompt(or terminal) and create project directory.
then create a .NET Core console project.
```
$ mkdir test
$ cd test
$ dotnet new console
```

# Add a Leettle.Data NuGet package
In this guide we use sqlite as a ADO.NET provider for convenient setup.
Use a following commands to install the Lettle.Data and System.Data.SQLite.Core package.
```
$ dotnet add package Leettle.Data
$ dotnet add package System.Data.SQLite.Core
```

# Create a POCO class and Prepare Main code
Use following codes to create a Account.cs file for Account class.
this POCO class will be used to map fetched data or bind parameters.
```csharp
using System;

namespace test
{
    public class Account
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public DateTime CreateDT { get; set; }
        public override string ToString()
        {
            return string.Format("{{id: {0}, name:\"{1}\", CreateDT: \"{2:o}\"}}", Id, Name, CreateDT);
        }
    }
}
```
Our console application's entry point is in the Program.cs.
Add a NewAccount method to create Account object. This method will be used in next section.
```csharp
using Leettle.Data;
using System;
using System.Collections.Generic;

namespace test
{
    class Program
    {
        static void Main(string[] args)
        {
            // all the following codes will be here
        }

        static Account NewAccount(int id, string name)
        {
            return new Account()
            {
                Id = id,
                Name = name,
                CreateDT = DateTime.Now
            };
        }
    }
}
```
# Create a LeettleDb object
LeettleDb immutable and thread-safe object is created through the LeettleDbBuilder object.
ConnectionType(any ADO.NET provider's connection class type) and connectionString is mandatory configuration.

Generally snake_case is used in the database and Camel case in the c#. But not all the time.
This differences makes mapping task (database column to object property) complex but you can control this by the BindStrategy configuration.

Each ADO.NET provider use different parameter indicator and this also configured at BindStrategy.
For example Mysql and SqlServer uses '@' but Oracle, PostgreSQl and Sqlite uses ':' as a parameter indicator.
```csharp
var leettleDb = new LeettleDbBuilder()
    .WithConnectionType(typeof(System.Data.SQLite.SQLiteConnection))
    .WithConnectionString("Data Source=:memory:;Version=3;New=True;")
    .WithBindStrategy(new CamelObjectSnakeDbBindStrategy(':'))
    .Build();
```

# Open a LeettleDb Connection and use API
LeettleDb Connection must be disposed after using it. To avoid a mistake always use with a using clause.
```csharp
using (var con = leettleDb.OpenConnection())
{
    // all the following codes will be here
}
```
LeettleDb provide two types of objects to execute queries.
The First is Command type. When you want to execute INSERT, UPDATE, DELETE... query invoke Connection.NewCommand method and disposing codes doesn't need.

The Second is Dataset type to execute SELECT query. this will be explained later.

Following codes will create ACCOUNT table in sqlite.
```csharp
con.NewCommand(
    "create table ACCOUNT (" +
    "    ID        integer primary key," +
    "    NAME      varchar(128)," +
    "    CREATE_DT datetime" +
    ")").Execute();
```
LeettleDb provides transaction API using delegator. if all the codes in the delegator are executed without error then commit will be invoked automatically. if you want to rollback in some condition then just throw Exception in the delegator.

Both command and dataset provide SetParam method to set each parameter. Additionally through the BindParam method you can set all the parameters using property of parameter object.

Following codes will insert two rows in ACCOUNT table.
```csharp
var initialAccounts = new List<Account>(new Account[] { NewAccount(1, "foo"), NewAccount(2, "bar") });
con.RunInTransaction(txCon =>
{
    foreach (var account in initialAccounts)
    {
        con.NewCommand("insert into ACCOUNT (ID, NAME, CREATE_DT) VALUES (:ID, :NAME, :CREATE_DT)")
            .BindParam(account)
            .Execute();
    }
});
```
Dataset object can be created Connection.NewDataset method.
OpenAndFetch return a single generic type object and disposing codes doesn't need.
```csharp
var foo = con.NewDataset("SELECT * FROM ACCOUNT WHERE ID = :ID")
    .SetParam("ID", 1)
    .OpenAndFetch<Account>();
Console.WriteLine("    - " + foo);
```
Invoke OpenAndFetchList to fetch generic type object list
```csharp
var accounts = con.NewDataset("SELECT * FROM ACCOUNT ORDER BY ID")
    .OpenAndFetchList<Account>();
foreach (var account in accounts)
{
    Console.WriteLine("    + " + account);
}
```
When you need to fetch a single Default data type value like string, int, DateTime invoke OpenAndFetchScalar.
```csharp
string nowOnDb = con.NewDataset("SELECT datetime('now','localtime')")
    .OpenAndFetchScalar<string>();
Console.WriteLine("    - " + nowOnDb);
```
When you need to fetch Default data type value list invoke OpenAndFetchScalarList.
```csharp
var ids = con.NewDataset("SELECT ID FROM ACCOUNT ORDER BY ID")
    .OpenAndFetchScalarList<string>();
foreach (var id in ids)
{
    Console.WriteLine("    + " + id);
}
```

You can download all the codes used in this guide at the [Leettle.Data.Example Project](https://github.com/parakago/Leettle.Data/tree/master/test/Leettle.Data.Example)