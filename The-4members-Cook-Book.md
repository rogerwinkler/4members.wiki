This cook book provides check lists and recipes for common repetitive tasks. Over time,
may be some of them may be replaced by generators.


#### Quick Links
- [Create Data Access Methods for New Database Tables](#create-data-access-methods-for-new-database-tables)


## Create Data Access Methods for New Database Tables

_**Note**: All replacements are case-sensitive!_

1. Copy file `Role.js -> Table.js` in `server/src/models`

	- `Role -> Table`

2. Copy file `RolesHelpers.js -> tableHelpers.js` in `server/src/db`
	
	- `RolesHelpers -> TableHelpers`
	- `roles -> table`
	- `Role -> Table`


3. Copy file `RolesController.js -> NewTableNameController.js` in `server/src/controllers`

	- `RolesHelpers -> TableHelpers`
	- `RolesController -> TableController`

4. Copy file `seed_roles.js -> seed_table.js` in `server/seed`

	- `RolesHelpers -> TableHelpers`
	- `roles -> table`
	- `Role -> Table`
	- `Roles -> Table`

5. Copy file `roles.json -> table.json` in `server/seed`

6. Copy file `test_roles.js -> test_table.js` in `server/test/integration`

	- `roles -> table`
	- `Role -> Table`
	- `Roles -> Table`
	- `role -> table`
