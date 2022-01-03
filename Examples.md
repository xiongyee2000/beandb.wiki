### Connect to database
To use BeanDB, you need to connect to the database first.

As an example, let's create a BeanDB instance first (using SqliteBeanDB). (Note the argument g_sqlite_db_1 is a directory containing the database files. (If it is empty, the constructor will automatically create all needed files and do initialization).

```
#include "org/jinsha/beandb/SqliteBeanDB.h"

BeanWorld* world = nullptr;
int err = 0;
const char* g_sqlite_db_1 = "./examples/data/sqlite_db_1";
SqliteBeanDB db(g_sqlite_db_1);
```

Then call getWorld() to obtain the pointer pointing to the world singleton instance bound to db. 
```
world = db.getWorld();
```

Then connect to the database:
```
err = db.connect();
if (err) return;

printf("db connected \n");
if (world->getProperties().size() > 0)
    printf("%d properties loaded automatically \n", world->getProperties().size() );
else 
    printf("error occurred \n");
```
Note all predefined global properties will be loaded from the database to the world. 

At last, disconnect the database:
```
db.disconnect();
printf("db disconnected \n");
if (world->getProperties().size() == 0)
    printf("properties unloaded automatically \n" );
else 
    printf("error occurred \n");
```
As you can see, all previously loaded global properties were unloaded after database is disconnected.


### Define global properties

### Undefine global properties

### Create bean instance

### Promary properties

### Array properties

### Relation properties

### Add native data

### Save bean

### Delete bean properties

### Load bean from database

### Unload bean from world

### Delete bean

### Unload all beans

### Load all data from database

### Unload all data from world

### Pages

### Property based search

### Pages

### Search subjects by given object

### Search all subjects of a relation property

### Search all objects of a relation property

