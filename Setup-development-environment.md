Prerequisites:
* Visual Studio 2019 (with .NET and C# support, it is the default when you install it)
* PostgreSQL 14 (see below on how to install)

You can develop without Visual Studio if you want and it is quite easy as well. You just need to install the .NET SDK and runtime so you can use the `dotnet` command. I think VSCode has good support for ASP.NET and C# but I have not tried it myself, Visual Studio is very convenient. Visual Studio is assumed in the rest of the guide but you should be able to do everything from the command line or from another IDE as well.

***
# Database

To start develop the backend you first need to have a database. A dockerized setup is being made that has all dependant services but until that is done this is the way to start. The database server we use is PosgreSQL and we are using version 14 which is the latest when this is written. We need a database `nexpo` accessable on `localhost:5432` with the username `nexpo` and the password `nexpo`. You can of course change this if you want by altering the ConnectionString in the appsettings.json or by setting the environment variable ConnectionString=....

The easiest way to do all this is by running the database as a docker container:

```
docker run -d --name nexpo_database -p 5432:5432 -e POSTGRES_USER=nexpo -e POSTGRES_PASSWORD=nexpo postgres:14
```

Open the solution (Nexpo.sln) in Visual Studio. It should install all dependencies when you run the project for the first time but the command line tools don't get installed automatically. Open the view at the bottom called "Developer PowerShell" and run the following command to install the tools:

```
dotnet tools restore
```

The next step is to run the database migrations so all the database tables get created. You need to do this every time a new migration is added (you will get notified about it if you forget). Open the same console as for the last command and run:

```
dotnet ef database update
```

# Visual Studio

All done! The database will be seeded on startup when you are running in the dev environment so you should be ready to go. Run the configuration that says "Nexpo", the Docker one can't access the database yet.

# Standalone

To run the backend from .NET without the need of Visual Studio you just need to run these commands:

```
dotnet restore
dotnet run --project Nexpo
```

The first command just needs to be run the first time since it downloads all dependencies