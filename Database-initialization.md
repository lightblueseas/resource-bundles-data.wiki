# create empty database

Before you can start the initialization process you have to create an empty database.

For create the sql-scripts from the entities you have to run the maven profile 'create-db'. This will start the hibernate3-maven-plugin and will create the database schema if it does not exists and create the schema.ddl file. If you run this the first time it will fail because the database does not exists yet. To prevent this you have to create an empty database with the given name.