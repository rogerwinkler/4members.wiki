Standard procedures give a quick overview of common and repetitive tasks.

_**Note**: For some of the tasks there are generators and tools (like `knex` and `faker` 
for example). If they can actually make our lives easier, just go ahead and drop us a line, 
we'd appreciate it._


#### Quick Links
- [Implementing Data Access Methods of New Tables](#implementing-data-access-methods-of-new-tables)
- [Populating Tables with Seed Data](#populating-tables-with-seed-data)
- [Regression Testing of Data Access Methods](#regression-testing-of-data-access-methods)


## Implementing Data Access Methods for New Tables
1. Go to directory `4members/db/` and create a file according to the following naming convention `ct_tablename.sql`, where `ct_` is short for `create`.

2. Fill `ct_tablename.sql` according to the following template. Most tables will have an `id` as primary
key. Column `active` indicates if a record is active or inactive. Remember, often records can not
be deleted because there are referential constraints. In this case records are just inactivated.
Adjust and enter columns as required:

    ```
    drop table tablename cascade;
    create table tablename
    {
        id interger  primary key,
        ....
        ....
        active       boolean
    };
    grant select, insert, update on table tablename to public;
    ```

    _**Note**: We've avoided columns `created_at` and `updated_at` on purpose. After over 30 years
    of experience with relational database applications, we've rarely found a business case where
    they were actually needed. Most of the time they just ended up consuming database resources._


3. Include the newly created script `ct_tablename.sql` into the master script `master.sql`. 

    _**Note**: Respect dependencies. Put scripts that reference foreign keys,
    after scripts that create the referenced objects._

    ```
    /* This master sql script file is used to create all 4members database 
    objects in dependable order */
    \i ct_access_codes.sql
    \i ct_roles.sql
    \i ct_roles_access_codes.sql  /* references tables roles and access_codes */
    \i ct_users.sql
    \i ct_users_roles.sql         /* references tables users and roles */
    \i ct_tablename.sql
    ```

4. In order to create the new table, you can either re-create the whole database:

    ```
    bash ct_db_4members.sh
    ```

    Or run the `master.sql` script via `psql` to (re-)create all objects of the database. 
    Or just run `ct_tablename.sql` to create table `tablename` via `psql`.

    _**Note**: Be careful, this script drops the whole database and recreates it.
    All data in the database is lost. **DO NOT APPLY IN A PRODUCTION ENVIRONMENT!**_

5. In *pgAdmin* you can check if your table has been created successfully and
correctly. You find your table in the following path:

    ```
    /PostgreSQL/Databases/4members/Schemas/public/Tables
    ```

7. Create table access methods. Start by creating a `TableNameHelpers.js` file in directory `server/src/db`.
In this helper file implement standard methods like these:

    ```
    findById(id)                  // returns the record of the given id 
    findByColumn(columnValue)     // returns records of the given value in the 
                                  // respective column
    insert(id, ..., active)       // inserts a new record, id is created if not
                                  // provided, unless active is set to false it 
                                  // is set to true 
    update(id, ..., active)       // updates the record of the given id, if active
                                  // is not set to false, it will be set to true
    updateColumn(id, columnValue) // updates a column of a record by the given value
    delete(id)                    // deletes the record of the given id
    activate(id)                  // sets active to true of the record of the given id
    inactivate(id)                // sets active to false of the record of the given id
    ```

There you go. There are your data access helper functions for the new table. If
you like you can go on and create seed data and load funtions to populate the new table.


## Populating Tables with Seed Data
1. In the `server/seed` directory create a file `tablename.json`. In this
json file create an array of table rows (objects) to populate your table.
Here's an example of table `roles`:

    ```
    [
        {
            "id"     : 1,
            "name"   : "admin",
            "dsc"    : "can create/enable/disable users and their privileges",
            "active" : true
        },
        {
            "id"     : 2,
            "name"   : "superuser",
            "dsc"    : "can create/update/delete code tables and customization parameters",
            "active" : true
        },
        {
            "id"     : 3,
            "name"   : "user",
            "dsc"    : "regular user of the application",
            "active" : true
        }
    ]
    ````

    _**NOTE**: If `id` is not provided, 4member's API will automatically create a unique `id`
    for each record. If `active` is not provided, `active` will automatically be set to `true`!_

    _**NOTE**: No matter to what `active` is set, unless it is set to `false`, it will be set to `true`.
    Thus if `active` is `null` or `undefined` it will automatically be set to `true`, which is handy but
    uncommon!_

2. Create a `loadTable()` function in file `server/seed/index.js`. See an example of
load function `loadRoles()`:

    ```
    ////////////////////////////////////////////////////////////////////
    // async function loadRoles () {}
    ////////////////////////////////////////////////////////////////////
    const roles = require('./roles.json')
    const RolesHelpers = require('../src/db/RolesHelpers')
    
    async function loadRoles () {
        for (var i=0; i<roles.length; i++) {
            try {
                const res = await RolesHelpers.insert(null, roles[i].name, roles[i].dsc, true)
                if (res.error) {
                    console.log('Error ' + res.error.code + ': ' + res.error.msg + '.')
                } else {
                    console.log('Success: Role "' + roles[i].name + '" inserted.')
                }
            } catch(e) {
                console.log(e.stack)
            }
        }
    }
    ```

3. Call your `loadTable()` function in the main routine of `server/seed/index.js`. Here's
again an example with `loadRoles()`:

    ```
    ////////////////////////////////////////////////////////////////////
    // MAIN FUNCTION RUNNING ALL OF THE LOADING FUNCTIONS ABOVE....
    ////////////////////////////////////////////////////////////////////
    (async () => {
        await loadAcessCodes()
        await loadRoles()
    })().catch(e => console.error(e.stack))
    ```

4. Call `npm run seed` from the `server` directory to populate your tables.


## Regression Testing of Data Access Methods

1. Create a json file `tablename.json` in directory `server/test`. Here is the example
of `roles.json`:

    ```
    [
        {
            "name": "testadmin",
            "dsc" : "test description of testadmin"
        },
        {
            "name": "testsuperuser",
            "dsc" : "test description of testsuperuser"
        },
        {
            "name": "testuser",
            "dsc" : "test description of testuser"
        }
    ]
    ```

    _**NOTE**: columns "id" and "active" are not provided. The IDs will be set to 
    the next available IDs. "active" will be set to true._

2. Create a file `testTablenameHelpers.js` in directory `server/test`. This file
includes the file `TablenameHelpers.js` containing the data access methods and 
the json file with the test data sets `tablename.json`. Here are the entries for
table roles in file `testRolesHelpers.js`:

    ```
    const RolesHelpers = require('../src/db/RolesHelpers')
    const roles = require('./roles.json')
    ```

2. Define a array variable `testIDs` to keep track of the generated test records:

    ```
    var testIDs = []
    ```

3. Write the helper functions required to test the data access methods. Here's an
example from `testRolesHelpers.js`. Note the naming conventions and the decoration
added to create a verbose log:

    ```
    // test findByName()
    // fills testIDs[] 
    async function test_findByName () {
      console.log('. *** START *** findByName() test roles...')
      testIDs =[]
      for (var i=0; i<roles.length; i++) {
        const rows = await RolesHelpers.findByName(roles[i].name)
        if (rows.length>0) { 
          console.log('.. role found: id=' + rows[0].id + ', name="' + rows[0].name + '"')
          testIDs.push(rows[0].id)
        } else {
          console.log('.. role of name="' + roles[i].name + '" not found')
        }
      }
      console.log('.. testIDs', testIDs)
      console.log('. *** END **** findByName() test roles...')
    }
    ```

4. Finally export method `test()` that can then be called from your test
orchestration routine. Here again an example from `testRolesHelpers.js`:

    ```
    module.exports = {
      async test () {
        console.log('START TEST ***** RolesHelpers (roles) *****')
        await test_findByName()
        await test_delete()
        await test_insert()
        await test_findById()
        await test_update()
        await test_delete()
        await test_insert()
        await test_updateName()
        await test_delete()
        await test_insert()
        await test_updateDsc()
        await test_delete()
        await test_insert()
        await test_inactivate()
        await test_activate()
        console.log('END  TEST ***** RolesHelpers (roles) *****')   
      } 
    }
    ```
