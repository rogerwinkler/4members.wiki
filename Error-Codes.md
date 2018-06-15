## Database Errors

Error Code | Message | Description | Status
---------- | ------- | ----------- | ------
1000 | Required column `name` not specified | Column `name` of table `access_codes` must not be null | deprecated
1001 | Access code of name `xxxx` already exists | Column `name` of table `access_codes` must be unique | deprecated
1002 | Access code of id `xxxx` already exists | Column `id` of table `access_codes` must be unique | deprecated
1003 | Required column `name` not specified | Column `name` of table `roles` must not be null | active
1004 | Access code of name `xxxx` already exists | Column `name` of table `access_codes` must be unique | deprecated
1005 | Access code of id `xxxx` already exists | Column `id` of table `roles` must be unique | deprecated
1006 | Role of id `xxxx` not found, id is not defined | Record of role to be updated does not exist | active
1007 | No such property `xxxx` | Query object contains an illegal property | active
1008 | Role not found | Role of given id not found in table "roles" | active
1009 | Role of id `xxxx` not found | Record of role to be deleted does not exist | active
1010 | Id missing in request parameter | Missing parameter "id" in http request PUT /:id | active
1011 | Route not supported | Route not supported, check http verb and path | active
1012 | No properties in http request PUT /:id | Http request body must contain at least one property | active
1013 | Id missing in request parameter | Missing parameter "id" in http request DELETE /:id | active
1014 | Method not allowed | Avoid unconciously deleting all objects | active
1015 | Access code of id `xxxx` not found, id is not defined | Record of access code to be updated does not exist | active
1016 | Access code not found | Access code of given id not found in table "access_codes" | active
1017 | Access code of id `xxxx` not found | Record of access code to be deleted does not exist | active
1018 | Username already in use | Username must be unique | active
1019 | User object can not be inserted | A problem occured inserting the users record into the database | active
1020 | Not a valid username | Username must consist of characters and numbers only, length from 2 to 30 | active
1021 | Not a valid email address | Email address must have a format of some.one@some.domain | active
1022 | Not a valid password | Password must consist of characters and numbers only, length from 8 to 60 | active
1023 | Invalid registration information | Registration validation failed | active
1024 | User not found | User of given id not found in table "users" | active
1025 | User of id `xxxx` not found, id is not defined | Record of user to be updated does not exist | active
1026 | No such user | User of specified username not found | active
1027 | Login failed | Incorrect credentials, login failed | active
1028 | Username and password required | Login failed, username and password must be present | active
1029 | Invalid token | Must provide a valid token in the authorization header | active
1030 | Token could not be verified | Token verification failed | active
1031 | Development shortcut not found | Development shortcut of given id not found in table "dev_shortcuts" | active
1032 | Development shortcut of id `xxxx` not found | Development shortcut to be deleted does not exist | active
1033 | Development shortcut of id `xxxx` not found, id is not defined | Development shortcut to be updated does not exist | active
1034 | Country not found | Development shortcut of given id not found in table "dev_shortcuts" | active
1035 | Country of id `xxxx` not found | Country to be deleted does not exist | active
1036 | Country of id `xxxx` not found, id is not defined | Country to be updated does not exist | active
1037 | Business unit not found | Business unit of given id not found in table "business_units" | active
1038 | Business unit of id `xxxx` not found | Business unit to be deleted does not exist | active
1039 | Business unit of id `xxxx` not found, id is not defined | Business unit to be updated does not exist | active
1040 | Business unit user not found | Business unit user not found in table "business_units_users" | active
1041 | Business unit user not found | Business unit user to be deleted does not exist | active
1042 | Business unit user not found, id is not defined | Business unit user to be updated does not exist | active
1043 | Full name must be of type string | Full name must be a string set up of characters | active
2000 | *PostgreSQL's error message* | Underlying PostgreSQL error | active
