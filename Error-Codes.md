## Database Errors

Error Code | Message | Description | Status
---------- | ------- | ----------- | ------
1000 | Required column `name` not specified | Column `name` of table `access_codes` must not be null | deprecated
1001 | Access code of name `xxxx` already exists | Column `name` of table `access_codes` must be unique | deprecated
1002 | Access code of id `xxxx` already exists | Column `id` of table `access_codes` must be unique | deprecated
1003 | Required column `name` not specified | Column `name` of table `roles` must not be null | active
1004 | Access code of name `xxxx` already exists | Column `name` of table `access_codes` must be unique | deprecated
1005 | Access code of id `xxxx` already exists | Column `id` of table `roles` must be unique | deprecated
1006 | Role of id `xxxx` not found | Record of role to be updated does not exist | active
1007 | No such property `xxxx` | Query object contains an illegal property | active
1008 | Role not found | Role of given id not found in table "roles" | active
1009 | Role of id `xxxx` not found | Record of role to be deleted does not exist | active
1010 | Id missing in request parameter | Missing parameter "id" in http request PUT /:id | active
1011 | Route not supported | Route not supported, check http verb and path | active
1012 | No properties in http request PUT /:id | Http request body must contain at least one property | active
1013 | Id missing in request parameter | Missing parameter "id" in http request DELETE /:id | active
1014 | Method not allowed | Avoid unconciously deleting all objects | active
1015 | Access code of id `xxxx` not found | Record of access code to be updated does not exist | active
1016 | Access code not found | Access code of given id not found in table "access_codes" | active
1017 | Access code of id `xxxx` not found | Record of access code to be deleted does not exist | active
2000 | *PostgreSQL's error message* | Underlying PostgreSQL error | active
