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
In BeanDB, global properties must be defined before they can be used.

```
const char* g_tmpDBDir = "./examples/data/sqlite_tmp_db";

SqliteBeanDB db(g_tmpDBDir);
BeanWorld* world = nullptr;
db.connect();
world = db.getWorld();

Property* p_int = world->defineProperty("p_int", Property::IntType);
printf("Property defined: id=%d, name=\"%s\", type=%d, valueType=%d \n", p_int->getId(), p_int->getName().c_str(), p_int->getType(), p_int->getValueType());

Property* p_array_int = world->defineArrayProperty("p_array_int", Property::IntType);
printf("Property defined: id=%d, name=\"%s\", type=%d, valueType=%d \n", p_array_int->getId(), p_array_int->getName().c_str(), p_array_int->getType(), p_array_int->getValueType());

Property* r1 = world->defineRelation("r1");
printf("Relation defined: id=%d, name=\"%s\", type=%d, valueType=%d \n", r1->getId(), r1->getName().c_str(), r1->getType(), r1->getValueType());

Property* r_array_1 =  world->defineArrayRelation("r_array_1");
printf("Relation defined: id=%d, name=\"%s\", type=%d, valueType=%d \n", r_array_1->getId(), r_array_1->getName().c_str(), r_array_1->getType(), r_array_1->getValueType());

db.disconnect();
```

### Undefine global properties
It is quite simple to undefine a global property.

```
SqliteBeanDB db(g_tmpDBDir);
BeanWorld* world = nullptr;
Bean* bean1 = nullptr;
Bean* bean2 = nullptr;
oidType beanId_1 = 0;
oidType beanId_2 = 0;

db.reInit();
db.connect();
world = db.getWorld();

Property* p_int = world->defineProperty("p_int", Property::IntType);
bean1 = world->newBean();
bean2 = world->newBean();
beanId_1 = bean1->getId();
beanId_2 = bean2->getId();
bean1->set(p_int, 1);
printf("Bean1 property set: property name=\"%s\", value=%d \n", p_int->getName().c_str(), bean1->get(p_int).asInt());
bean2->set(p_int, 2);
printf("Bean2 property set: property name=\"%s\", value=%d \n", p_int->getName().c_str(), bean2->get(p_int).asInt());

world->undefineProperty(p_int);
printf("property p_int undefined \n");
if (!bean1->isMember("p_int")) {
    printf("bean1 does not have property p_int now. \n");
} else {
    printf("error occurred \n");
}

if (!bean2->isMember("p_int")) {
    printf("bean2 does not have property p_int now. \n");
} else {
    printf("error occurred \n");
}

db.disconnect();
```
Note once a global property is undefined, the property existing on all beans will be deleted.


### Create bean instance
Use World::newBean() method to create a bean instance.

```
db.connect();
world = db.getWorld();

bean = world->newBean();
printf("Bean created: id=%d \n", bean->getId());
```
Note a bean does not contain any property when it is created, i.e. it is an empty instance.

### Primary properties
For primary properties, you can use get()/set() to get or set the property value.

```
...
Property* p_int = world->defineProperty("p_int", Property::IntType);
bean = world->newBean();
bean->set(p_int, 1);

int p_int_value = 0;
p_int_value = bean->get("p_int").asInt();
printf("Bean property set: name=\"%s\", value=%d \n", p_int->getName().c_str(), p_int_value);
...
```
Note the get() method will return a Json::Value object, and you need to use type casting to get the primary value.

### Primary array properties
For primary array properties, you must add it to a bean first, and then call append() to append elements. 
```
Property* p_array_int = world->defineArrayProperty("p_array_int", Property::IntType);
bean = world->newBean();
bean->addArray(p_array_int);
printf("array property \"%s\" added for bean (id=%d, value=%d) \n", p_array_int->getName().c_str(), bean->getId());

bean->append(p_array_int, 0);
value1 = bean->getAt(p_array_int, 0).asInt();
printf("value of p_array_int[0]: %d\n", value1);

bean->append(p_array_int, 1);
value2 = bean->getAt(p_array_int, 1).asInt();
printf("value of p_array_int[1]: %d\n", value2);
```

For primary array properties, you can call getAt()/setAt() to get/set the value of a given element. 
```
bean->setAt(p_array_int, 0, 100);
value1 = bean->getAt(p_array_int, 0).asInt();
printf("value %d set to bean's array property (name=\"%s\") at %d \n", value1,  p_array_int->getName().c_str(), 0);
bean->setAt(p_array_int, 1, 101);
value2 = bean->getAt(p_array_int, 1).asInt();
printf("value %d set to bean's array property (name=\"%s\") at %d \n", value2, p_array_int->getName().c_str(), 1);
```

### Relation properties
For relation properties, you can use setRelation() to set the relation property value, i.e. set the relation between two beans.
```
...
Property* p_r1 = world->defineRelation("r1");
bean1 = world->newBean();
bean2 = world->newBean();
bean1->setRelation(p_r1, bean2);
objectId = bean1->getRelation(p_r1);
printf("Relation created: subjectId=%d, relation=\"%s\", objectId=%d \n", bean1->getId(), p_r1->getName().c_str(), objectId);
...
```
Note you can use Bean::getRelation() to get the value of a relation property, which is the id of the object bean of the triple.

### Relation array properties
For relation array relation properties, you must add it to bean instance first, and then use appendRelation() to append elements.
```
Property* r_array_1 = world->defineArrayRelation("r_array_1");
bean1 = world->newBean();
bean2 = world->newBean();
bean3 = world->newBean();
bean1->addArray(r_array_1);
bean1->appendRelation(r_array_1, bean2);
bean1->appendRelation(r_array_1, bean3);
printf("Bean's (id=%d) relations (name=\"%s\"): \n", bean1->getId(), r_array_1->getName().c_str());
printf("objectId=%d \n", bean1->getRelationAt(r_array_1, 0));
printf("objectId=%d \n", bean1->getRelationAt(r_array_1, 1));
```

For relation array properties, you can call getRelationAt()/setRelationAt() to get/set the value of an array property element.

```
bean1->setRelationAt(r_array_1, 0, bean1);
bean1->setRelationAt(r_array_1, 1, bean1);
printf("Bean's (id=%d) relations (name=\"%s\"): \n", bean1->getId(), r_array_1->getName().c_str());
printf("objectId=%d \n", bean1->getRelationAt(r_array_1, 0));
printf("objectId=%d \n", bean1->getRelationAt(r_array_1, 1));
```

### Add native data

```
SqliteBeanDB db(g_tmpDBDir);
BeanWorld* world = nullptr;
Bean* bean = nullptr;
Json::Value nativeData;

nativeData["root"] = Json::Value(Json::objectValue);
nativeData["root"]["np1"] = 1;
nativeData["root"]["np2"] = "dummy";

db.reInit();
db.connect();
world = db.getWorld();

bean = world->newBean();
bean->setNativeData(nativeData);
nativeData = Json::Value::nullRef;
nativeData = bean->getNativeData();

printf("Bean's nativeData: \"%s\" \n", nativeData.toStyledString().c_str());

db.disconnect();
```


### Save bean
Bean::save() method is used to save bean data into the database.
```
    ...
    bean = world->newBean();
    p_int = world->getProperty("p_int");
    p_bool = world->getProperty("p_bool");
    p_str = world->getProperty("p_str");
    bean->set(p_int, 1, false);
    bean->set(p_bool, true, false);
    bean->set(p_str, "str", false);
    bean->save();
    printf("Bean property values saved \n");
    ...
```
Note the default value of saveAtOnce in Bean::set(Property* property,  const Json::Value& value, bool saveAtOnce) is true (save at once). If set to false, the changes will not be written to database until user call save(). Generally speaking, it can achieve better performance by calling multiple set() with saveAtOnce set to false and then calling one save().


### Delete bean properties
Bean::remove(Property* property) Method is used to delete a property of a bean.

```
    ...
    db.connect();
    world = db.getWorld();

    Property* p_int = world->defineProperty("p_int", Property::IntType);
    Property* r1 = world->defineRelation("r1");
    Property* p_array_int = world->defineArrayProperty("p_array_int", Property::IntType);
    Property* r_array = world->defineArrayRelation("r_array");

    bean1 = world->newBean();
    bean1->set(p_int, 1);
    printf("Bean property set: property name=\"%s\", value=%d \n", p_int->getName().c_str(), bean1->get(p_int).asInt());
    bean1->remove(p_int);
    if (bean1->get(p_int).isNull())
        printf("Bean property (name=\"%s\") removed. \n", p_int->getName().c_str());
    else 
        printf("error occurred\n");

    bean1->addArray(p_array_int);
    bean1->append(p_array_int, 0);
    bean1->append(p_array_int, 1);
    printf("Bean array property (name=\"%s\") has %d elements. \n", p_array_int->getName().c_str(), bean1->size(p_array_int));
    bean1->remove(p_array_int);
    if (bean1->size(p_array_int) == 0) 
        printf("Bean array property (name=\"%s\") removed. \n", p_array_int->getName().c_str());
    else
        printf("error occurred\n");

    bean2 = world->newBean();
    bean3 = world->newBean();
    bean1->setRelation(r1, bean2);
    printf("Bean relation set: relation name=\"%s\", objectBeanId=%d \n", r1->getName().c_str(), bean1->getRelation(r1));
    bean1->remove(r1);
    if (bean1->getRelation(r1) == 0)
        printf("Bean relation (name=\"%s\") removed. \n", r1->getName().c_str());
    else
        printf("error occurred\n");

    bean1->addArray(r_array);
    bean1->appendRelation(r_array, bean2);
    bean1->appendRelation(r_array, bean3);
    printf("Bean array relation (name=\"%s\") has %d elements. \n", r_array->getName().c_str(), bean1->size(r_array));
    bean1->remove(r_array);
    if (bean1->size(r_array) == 0) 
        printf("Bean array relation (name=\"%s\") removed. \n", r_array->getName().c_str());
    else
        printf("error occurred\n");

    db.disconnect();
    ...
```
This method can be used to delete either a primary property, primary array property, relation property, or array relation property.

### Delete element from an array property
Bean::removeAt() is used to delete an element from an array property (either primary/relation).
```
    ...
    db.connect();
    world = db.getWorld();

    Property* p_array_int = world->defineArrayProperty("p_array_int", Property::IntType);
    Property* r_array = world->defineArrayRelation("r_array");

    bean1 = world->newBean();
    bean1->addArray(p_array_int);
    bean1->append(p_array_int, 0);
    bean1->append(p_array_int, 1);
    printf("Bean array property (name=\"%s\") has %d elements. \n", p_array_int->getName().c_str(), bean1->size(p_array_int));
    bean1->removeAt(p_array_int, 0);
    if (bean1->getAt(p_array_int, 0).asInt() == 1) 
        printf("Bean array property (name=\"%s\") removed at index 0. \n", p_array_int->getName().c_str());
    else
        printf("error occurred\n");

    bean2 = world->newBean();
    bean3 = world->newBean();

    bean1->addArray(r_array);
    bean1->appendRelation(r_array, bean2);
    bean1->appendRelation(r_array, bean3);
    printf("Bean array relation (name=\"%s\") has %d elements. \n", r_array->getName().c_str(), bean1->size(r_array));
    bean1->removeAt(r_array, 0);
    if (bean1->getRelationAt(r_array, 0) == bean3->getId()) 
        printf("Bean array relation (name=\"%s\") removed at index 0. \n", r_array->getName().c_str());
    else
        printf("error occurred\n");

    db.disconnect();
    ...
```

### Delete native data

```
    ...
    Json::Value nativeData;

    nativeData["root"] = Json::Value(Json::objectValue);
    nativeData["root"]["np1"] = 1;
    nativeData["root"]["np2"] = "dummy";

    db.reInit();
    db.connect();
    world = db.getWorld();

    bean = world->newBean();
    bean->setNativeData(nativeData);
    nativeData = Json::Value::nullRef;
    nativeData = bean->getNativeData();

    printf("Bean's nativeData: \"%s\" \n", nativeData.toStyledString().c_str());

    bean->removeNativeData();
    nativeData = bean->getNativeData();
    if (nativeData.isNull())
        printf("native data removed \n"); 
    else
        printf("error occurred\n");
    ...
```


### Load bean from database
World::getBean(oidType beanId, boolean loadFromDB = true) is used to load a bean from database.
```
    ...
    SqliteBeanDB db(g_sqlite_db_1);
    BeanWorld* world = nullptr;
    int err = 0;
    Bean* bean = nullptr;
    oidType beanId = 0;

    db.connect();
    world = db.getWorld();
    bean = world->getBean(999);
    if (bean == nullptr)
        printf("No such bean in db (beanId=%d) \n", 999);
    else 
        printf("error occurred \n"); 
    
    bean = world->getBean(1);
    if (bean != nullptr)
        printf("bean loaded from db (beanId=%d) \n", bean->getId());
    else 
        printf("error occurred \n"); 

    bean = world->getBean(1);
    if (bean != nullptr)
        printf("bean already loaded from db (beanId=%d) \n", bean->getId());
    else 
        printf("error occurred \n"); 

    db.disconnect();
    ...
```
getBean() will firstly look up the bean by id in the bean set cached by the world: if it is found, then return the pointer to the bean; otherwise do following according to the loadFromDB argument:
* If loadFromDB is true, then try to load it from database: if the bean is found in the database then cache it in the world and return the pointer to the bean; otherwise return null;
* If loadFromDB is false, then return null;

### Unload bean from world
Bean::unloadBean(oidType id) is used to unload a bean, i.e. remove it from the cache in the world.

```
    ...
    bean = world->getBean(1);
    ...
    world->unloadBean(bean);
    ...
```

### Delete bean

```
    ...
    bean = world->getBean(1);
    ...
    world->deleteBean(bean);
    ...
```
Note the method will permanently delete the bean from the database. And all relations pointing to this bean will be removed (similar to the operation of deleting a foreign key in the relational database).

### Unload all beans
World::unloadAllBeans() is used to unload (remove from cache) all loaded beans in the world.
```
    ...
    world->getBean(1);
    world->getBean(2);
    if (world->getCachedNumOfBeans() == 2)
        printf("2 beans loaded \n");
    else 
        printf("error occurred \n"); 

    world->unloadAllBeans();
    if (world->getCachedNumOfBeans() == 0)
        printf("2 beans unloaded \n");
    else 
        printf("error occurred \n"); 
    ...
```


### Load all data from database
World::loadAll() is used to load all data (all global properties and beans) from database ().
```
    world->loadAll();
```
This method is used for the full-load mode, i.e. load all data from database into memory. For those small-scaled databases, this can greatly improve the time performance, while it will consume more memory space.

### Unload all data from world
World::unloadAll() is used to unload all data from the world (clear all).

```
world->unloadAll();
```
This method is usually used to switch from full-load mode to part-load mode.

### Pages
BeanDB provides a simple page control: Page.

Page is a template which implements several basic methods for paging:

- getSize()
- getPageSize()
- getPageIndex()
- next()
- prev()
- at()
- gotoPage()

BeanIdPage is a parameterized template class of Page. The usage is as shown below:

```
void example_page()
{
    SqliteBeanDB db(g_sqlite_db_1);
    BeanWorld* world = nullptr;
    int err = 0;
    Bean* bean = nullptr;
    oidType beanId = 0;

    db.connect();
    world = db.getWorld();

    BeanIdPage* page = world->getAllBeans(2);
    printf("world::getAllBeans() called with page size set to %d \n", page->getPageSize());
    if (page != nullptr) {
        printf("do forward traverse: \n");
        do {
            for (int i = 0; i < page->size(); i++) {
                printf("bean: id=%d \n", page->at(i));
            }
        } while (page->next() == 0);

        printf("do backward traverse: \n");
        do {
            for (int i = 0; i < page->size(); i++) {
                printf("bean: id=%d \n", page->at(i));
            }
        } while (page->prev() == 0);

        printf("goto first page...");
        err = page->gotoPage(0);
        if (err == 0) {
            printf("%d elements in the first page: \n", page->size());
            for (int i = 0; i < page->getPageSize(); i++) {
                printf("  bean: id=%d \n", page->at(i));
            }
        } else {
            printf("error occurred\n");
        }

        printf("goto 2nd page...");
        err = page->gotoPage(1);
        if (err == 0) {
            printf("%d elements in the 2nd page: \n", page->size());
            for (int i = 0; i < page->size(); i++) {
                printf("  bean: id=%d \n", page->at(i));
            }
        } else {
            printf("2nd page does not exist \n");
        }

        printf("goto 3rd page...");
        err = page->gotoPage(2);
        if (err == 0) {
            printf("%d elements in the 2n3rd page: \n", page->size());
            for (int i = 0; i < page->size(); i++) {
                printf("  bean: id=%d \n", page->at(i));
            }
        } else {
            printf("3rd page does not exist \n");
        }
    } else {
        printf("error occurred\n");
    }

    if (page != nullptr) delete page;

    db.disconnect();
}
```

Note the page instance shall be deleted when it is not going to be used any more.

### Property based search
BeanDB provides basic property value based search.

 **Example codes for search conditions as "=="** 

```
void example_world_findEqual()
{
    SqliteBeanDB testdb(g_tmpDBDir);
    BeanWorld *world = nullptr;
    TestHelper testHelper;
    int err = 0;
    Json::Value value;
    BeanIdPage* page = nullptr;

    testdb.reInit();
    testdb.connect();
    world = testdb.getWorld();
    initTestHelper(testHelper, world);

    Bean* bean1 = world->newBean();
    Bean* bean2 = world->newBean();

    bean1->set(testHelper.p_str, "hello");
    bean1->set(testHelper.p_bool_0, false);
    bean1->set(testHelper.p_int, 1);
    bean1->set(testHelper.p_uint, 2U);

    bean2->set(testHelper.p_str, "hello");
    bean2->set(testHelper.p_bool_0, false);
    bean2->set(testHelper.p_int, 1);
    bean2->set(testHelper.p_uint, 2U);

    page = world->findEqual(testHelper.p_str, "hello");
    for (size_t i = 0; i < page->size(); i++)
    {
        printf("bean: id=%d, property=%s, value=%s \n", 
            page->at(i),
            testHelper.p_str->getName().c_str(),
            world->getBean(page->at(i))->get(testHelper.p_str).asCString());
    }
    if (page != nullptr) delete page;

    page = world->findEqual(testHelper.p_bool_0, false);
    for (size_t i = 0; i < page->size(); i++)
    {
        printf("bean: id=%d, property=%s, value=%s \n", 
            page->at(i),
            testHelper.p_bool_0->getName().c_str(),
            world->getBean(page->at(i))->get(testHelper.p_bool_0).asBool() ? "true" : "false");
    }
    if (page != nullptr) delete page;

    page = world->findEqual(testHelper.p_int, (int_t)1);
    for (size_t i = 0; i < page->size(); i++)
    {
        printf("bean: id=%d, property=%s, value=%d \n", 
            page->at(i),
            testHelper.p_int->getName().c_str(),
            world->getBean(page->at(i))->get(testHelper.p_int).asInt());
    }
    if (page != nullptr) delete page;

    page = world->findEqual(testHelper.p_uint, (uint_t)2U);
    for (size_t i = 0; i < page->size(); i++)
    {
        printf("bean: id=%d, property=%s, value=%u \n", 
            page->at(i),
            testHelper.p_uint->getName().c_str(),
            world->getBean(page->at(i))->get(testHelper.p_uint).asUInt());
    }
    if (page != nullptr) delete page;

    testdb.disconnect();
}
```


 **Example codes for search conditions as ">=":** 

```
void example_world_findGreaterEqual()
{
    SqliteBeanDB testdb(g_tmpDBDir);
    BeanWorld *world = nullptr;
    TestHelper testHelper;
    int err = 0;
    Json::Value value;
    BeanIdPage* page = nullptr;

    testdb.reInit();
    testdb.connect();
    world = testdb.getWorld();
    initTestHelper(testHelper, world);

    Bean* bean1 = world->newBean();
    Bean* bean2 = world->newBean();
    Bean* bean3 = world->newBean();

    find_beanInit(testHelper, bean1, bean2, bean3);

    page = world->findGreaterEqual(testHelper.p_real, 0.0);
    if (page != nullptr && page->size() == 3) {
        printf("There are %d bean(s) whose property (name=%s) value is greater equal to 0.0. \n", 
            page->size(), testHelper.p_real->getName().c_str());
    } else {
        printf("error occurred \n");
    }
    if (page != nullptr) delete page;

    page = world->findGreaterEqual(testHelper.p_real, 1.0);
    if (page != nullptr && page->size() == 3) {
        printf("There are %d bean(s) whose property (name=%s) value is greater equal to 1.0. \n", 
            page->size(), testHelper.p_real->getName().c_str());
    } else {
        printf("error occurred \n");
    }
    if (page != nullptr) delete page;

    page = world->findGreaterEqual(testHelper.p_real, 2.0);
    if (page != nullptr && page->size() == 2) {
        printf("There are %d bean(s) whose property (name=%s) value is greater equal to 2.0. \n", 
            page->size(), testHelper.p_real->getName().c_str());
    } else {
        printf("error occurred \n");
    }
    if (page != nullptr) delete page;

    page = world->findGreaterEqual(testHelper.p_real, 3.0);
    if (page != nullptr && page->size() == 1) {
        printf("There are %d bean(s) whose property (name=%s) value is greater equal to 3.0. \n", 
            page->size(), testHelper.p_real->getName().c_str());
    } else {
        printf("error occurred \n");
    }
    if (page != nullptr) delete page;

    testdb.disconnect();
}


```


 **Example codes for search conditions as "like" (only applicable to string type)：** 


```
void example_world_findLike()
{
    SqliteBeanDB db(g_tmpDBDir);
    BeanWorld *world = nullptr;
    TestHelper testHelper;
    int err = 0;
    Json::Value value;
    BeanIdPage* page = nullptr;

    db.reInit();
    db.connect();
    world = db.getWorld();
    initTestHelper(testHelper, world);

    Bean* bean1 = world->newBean();
    oidType beanId_1 = bean1->getId();
    Bean* bean2 = world->newBean();
    oidType beanId_2= bean2->getId();
    Bean* bean3 = world->newBean();
    oidType beanId_3 = bean3->getId();

    bean1->set(testHelper.p_str, "beandb");
    bean2->set(testHelper.p_str, "is");
    bean3->set(testHelper.p_str, "amazing!");

    bean1->addArray(testHelper.p_array_str);
    bean2->addArray(testHelper.p_array_str);
    bean3->addArray(testHelper.p_array_str);

    bean1->append(testHelper.p_array_str, "bean1 #1");
    bean1->append(testHelper.p_array_str, "bean1 #2");
    bean2->append(testHelper.p_array_str, "bean2 #1");
    bean2->append(testHelper.p_array_str, "bean2 #2");
    bean3->append(testHelper.p_array_str, "bean3 #1");
    bean3->append(testHelper.p_array_str, "bean3 #2");

    page = world->findLike(testHelper.p_str, "%a%");
    if (page != nullptr && page->size() > 0) {
        for (size_t i = 0; i < page->size(); i++)
        {
            printf("bean: id=%d, property=%s, value=%s \n", page->at(i), 
                testHelper.p_str->getName().c_str(),  
                world->getBean(page->at(i))->get(testHelper.p_str).asCString());
        }
    } else {
        printf("error occurred \n");
    }
    if (page != nullptr) delete page;

    page = world->findLike(testHelper.p_array_str, "bean1%");
    if (page != nullptr && page->size() > 0) {
        for (size_t i = 0; i < page->size(); i++)
        {
            printf("bean: id=%d, property=%s \n", page->at(i), 
                testHelper.p_str->getName().c_str());
        }
    } else {
        printf("error occurred \n");
    }
    if (page != nullptr) delete page;

    db.disconnect();
}
```

Other conditions like "<"/"<=" are supported in BeanDB's property value based search. Check doxygen documentations for more detail.

### Search subjects by given object
To search subjects by a given object, you can still use the World::findEqual() method, as shown below:

```
SqliteBeanDB testdb(g_tmpDBDir);
BeanWorld *world = nullptr;
TestHelper testHelper;
int err = 0;
Json::Value value;
BeanIdPage* page = nullptr;

testdb.reInit();
testdb.connect();
world = testdb.getWorld();
initTestHelper(testHelper, world);

Bean* bean1 = world->newBean();
Bean* bean2 = world->newBean();
Bean* bean3 = world->newBean();
oidType beanId_1 = bean1->getId();
oidType beanId_2 = bean2->getId();
oidType beanId_3 = bean3->getId();

bean1->setRelation(testHelper.r1, bean3);
bean2->setRelation(testHelper.r1, bean3);
bean3->setRelation(testHelper.r1, bean3);
bean1->addArray(testHelper.r_array_1);
bean2->addArray(testHelper.r_array_1);
bean3->addArray(testHelper.r_array_1);
bean1->appendRelation(testHelper.r_array_1, bean1);
bean1->appendRelation(testHelper.r_array_1, bean2);
bean1->appendRelation(testHelper.r_array_1, bean3);
bean2->appendRelation(testHelper.r_array_1, bean1);
bean2->appendRelation(testHelper.r_array_1, bean2);
bean2->appendRelation(testHelper.r_array_1, bean3);
bean3->appendRelation(testHelper.r_array_1, bean1);
bean3->appendRelation(testHelper.r_array_1, bean2);
bean3->appendRelation(testHelper.r_array_1, bean3);

page = world->findEqual(testHelper.r1, bean3->getId());
if (page != nullptr) {
    printf("All beans that are subjects of bean3 on relation (name=%s): \n", 
        testHelper.r1->getName().c_str());
    do {
        for (size_t i = 0; i < page->size(); i++) {
            printf("  bean: id=%d \n", page->at(i));
        } 
    } while (page->next() == 0);
    delete page;
} else {
    printf("error occurred \n");
}

page = world->findEqual(testHelper.r_array_1, bean1->getId());
if (page != nullptr) {
    printf("All beans that are subjects of bean1 on relation (name=%s): \n", 
        testHelper.r_array_1->getName().c_str());
    do {
        for (size_t i = 0; i < page->size(); i++) {
            printf("  bean: id=%d \n", page->at(i));
        } 
    } while (page->next() == 0);
     delete page;
} else {
    printf("error occurred \n");
}

testdb.disconnect();
```

### Search all subjects of a relation property
World::findSubjects() is used to search all beans that are subjects of a given relation property.

```

void example_findSubjects()
{
    SqliteBeanDB testdb(g_tmpDBDir);
    BeanWorld *world = nullptr;
    TestHelper testHelper;
    int err = 0;
    Json::Value value;
    BeanIdPage* page = nullptr;

    testdb.reInit();
    testdb.connect();
    world = testdb.getWorld();
    initTestHelper(testHelper, world);

    Bean* bean1 = world->newBean();
    Bean* bean2 = world->newBean();
    Bean* bean3 = world->newBean();

    bean1->setRelation(testHelper.r1, bean3);
    bean2->setRelation(testHelper.r1, bean3);
    page = world->findSubjects(testHelper.r1);
    if (page != nullptr && page->size() == 2) {
        printf("property r1 has %d subjects: \n", page->size());
        printf("  bean: id=%d \n", page->at(0));
        printf("  bean: id=%d \n", page->at(1));
    } else {
        printf("error ocurred \n");
    }
    if (page != nullptr) delete page;

    bean1->addArray(testHelper.r_array_1);
    bean2->addArray(testHelper.r_array_1);
    bean1->appendRelation(testHelper.r_array_1, bean1);
    bean1->appendRelation(testHelper.r_array_1, bean2);
    bean2->appendRelation(testHelper.r_array_1, bean1);
    bean2->appendRelation(testHelper.r_array_1, bean2);
    page = world->findSubjects(testHelper.r_array_1);
    if (page != nullptr && page->size() == 2) {
        printf("property r_array_1 has %d subjects: \n", page->size());
        printf("  bean: id=%d \n", page->at(0));
        printf("  bean: id=%d \n", page->at(1));
    } else {
        printf("error ocurred \n");
    }
    if (page != nullptr) delete page;

    testdb.disconnect();
}
```

### Search all objects of a relation property
World::getObjects() is used to search all beans that are objects of a given relation property.

```
void example_world_findObjects()
{
    SqliteBeanDB testdb(g_tmpDBDir);
    BeanWorld *world = nullptr;
    TestHelper testHelper;
    int err = 0;
    Json::Value value;
    BeanIdPage* page = nullptr;

    testdb.reInit();
    testdb.connect();
    world = testdb.getWorld();
    initTestHelper(testHelper, world);

    Bean* bean1 = world->newBean();
    Bean* bean2 = world->newBean();
    Bean* bean3 = world->newBean();

    bean1->setRelation(testHelper.r1, bean1);
    bean2->setRelation(testHelper.r1, bean2);
    page = world->findObjects(testHelper.r1);
    if (page != nullptr && page->size() == 2) {
        printf("property r1 has %d objects: \n", page->size());
        printf("  bean: id=%d \n", page->at(0));
        printf("  bean: id=%d \n", page->at(1));
    } else {
        printf("error ocurred \n");
    }
    if (page != nullptr) delete page;

    bean1->addArray(testHelper.r_array_1);
    bean2->addArray(testHelper.r_array_1);
    bean1->appendRelation(testHelper.r_array_1, bean1);
    bean1->appendRelation(testHelper.r_array_1, bean2);
    bean2->appendRelation(testHelper.r_array_1, bean2);
    bean2->appendRelation(testHelper.r_array_1, bean3);
    page = world->findObjects(testHelper.r_array_1);
    if (page != nullptr && page->size() == 3) {
        printf("property r_array_1 has %d objects: \n", page->size());
        printf("  bean: id=%d \n", page->at(0));
        printf("  bean: id=%d \n", page->at(1));
        printf("  bean: id=%d \n", page->at(2));
    } else {
        printf("error ocurred \n");
    }
    if (page != nullptr) delete page;
    
    testdb.disconnect();
}
```

