## Tuples

It is a convenient feature presented in a kotlin lang, that I decided to add.
f you need to have a variable containing 2 or 3 objects and the methods 
to work with, that will use the classes of those objects as return types and parameters, then its your choice.

There are 2 types of tuples added: 
- Nullable
- NotNull, or Record

The difference between them is only about the lombok annotations used.

You can find the list of tuple classes [here](https://github.com/Phoenix-Ra/AtumModCore/tree/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/tuples)


## Registry
[This feature](https://github.com/Phoenix-Ra/AtumModCore/tree/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/registry)
can help you to work with data that needs to have an id and track when it is registered and when it is removed.

It basically replaces the HashMap<> usage in that case

**How to use it:**

First you need to create the class implementing [Registrable](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/registry/Registrable.java).

Then, where it is more convenient for you, add field with type [Registry](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/registry/Registry.java) < Generic of class you created earlier >


## Input
IN DEVELOPMENT