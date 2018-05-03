## Standard Procedures




### Implementing Data Access Methods of New Tables
1. Go to directory `4members/db/` and create a file according to the following naming convention `ct_tablename.sql`, where `ct_` is short for `create`.

2. Fill `ct_tablename.sql` according to the following template. Most tables will have an `id` as primary
key and a column `active` to indicate if a record is active or has been *deleted*, but adjust and enter
columns as required:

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
3. hhhhhkglfgg	

