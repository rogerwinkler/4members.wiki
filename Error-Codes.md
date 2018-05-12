## Database Errors

Error Code | Message | Description
---------- | ------- | -----------
1000 | Required column `name` not specified | Column `name` of table `access_codes` must not be null
1001 | Access code of name `xxxx` already exists | Column `name` of table `access_codes` must be unique
1002 | Access code of id `xxxx` already exists | Column `id` of table `access_codes` must be unique
1003 | Required column `name` not specified | Column `name` of table `roles` must not be null
1004 | Access code of name `xxxx` already exists | Column `name` of table `roles` must be unique
1005 | Access code of id `xxxx` already exists | Column `id` of table `roles` must be unique
1006 | Role of id `xxxx` not found | Role record to be updated does not exist
1007 | No such property `xxxx` | Query object contains an illegal property
1008 | Role not found | Role of given id not found in table "roles"
2000 | *PostgreSQL's error message* | Underlying PostgreSQL error

