The state service stores collections of objects, where each collection has a list of allowed state changes.
These changes are written as normal Javascript functions that are applied atomically to instances.
They support restrictions on who can apply them, failure cases (eg 'not enough money' for a shop purchase state change)
and can be used to model anything from secure player inventories to world state.

Collections can also advertise general information; a user collection might want to advertise
the list of available items to purchase, along with their prices.

The state service is configured with the `config.state.data` property;
this points at the module from which your collections are exported.

```javascript
module.exports = {
	...
	state: {
		data: 'test/sample_data/',
		...
	},
	...
}
```

Here's an example config, from the unit tests, that exports a `users` collection.

`index.js`
```javascript
'use strict'

const errors = require('./errors')
const users = require('./users')

module.exports = {
	collections: {
		users,
	},
}
```

`users.js`
```javascript
'use strict'

const errors = require('./errors')

class TestUser
{
	constructor()
	{
		this.currency = 0
		this.items = []
	}
}

const items = {
	cheapItem: { cost: 100 },
	expensiveItem: { cost: 200 },
}

const buyItem = {
	apply: function*(testUser, params)
	{
		const item = items[params.itemName]
		if (!item)
		{
			return errors.itemNotFoundError
		}
		
		if (testUser.currency < item.cost)
		{
			return errors.notEnoughCurrencyError
		}
		
		testUser.currency -= item.cost
		testUser.items.push(params.itemName)
	},
	test: function*(user, id)
	{
		return user.id == id
	}
}

const grantCurrency = {
	apply: function*(testUser, params)
	{
		testUser.currency += params.currency
	},
	test: function*(user)
	{
		return user.privileges.server
	},
}

module.exports = {
	InstanceType: TestUser,
	changes: {
		buyItem,
		grantCurrency,
	},
	advertised: {
		items: items,
	},
}
```

As you can see, the `users` module defines a list of state changes that can be applied to the user collection.
It sets the instance type, which is what we use to default construct the instances when modified for the first time.

The `buyItem` change has two different failure cases, which would be returned to the client as an error.
If all the checks succeed, then we apply the modifications to the instance, by removing some currency
and adding the item, and then we commit the document to the database.

We also verify that the user trying to buy the item is actually the user that this instance corresponds to,
in the `test` function.

The `grantCurrency` change is simpler, but has a more restrictive check; only users with the `server` privilege
are allowed to apply this change to instances. This allows you to have changes that can only be applied by
your authoritative game servers if needed, to prevent cheating.

Finally, the `items` table that we use for purchases is included in the `advertised` data for this collection.
Connected users can query the advertised data for a collection, so this is a good place to expose any information
that might be useful to drive your users' UI.

# API
## /state/collection
Params:
```json
{
	"collection": "collectionName"
}
```
Response:
```json
[
	{
		"_id": "some_instance",
		"propertyA": "value",
		"propertyB" "anotherValue"
	},
	{
		"_id": "another_instance",
		"propertyA": "value"
	},
]
```

## /state/advertised
Params:
```json
{
	"collection": "collectionName"
}
```
Response (contents of the `advertised` object are game-specific):
```json
{
	"advertised": { }
}
```

## /state/instance
Params:
```json
{
	"collection": "collectionName",
	"instance": "specific_id"
}
```
Response:
```json
{
	"_id": "specific_id",
	"propertyA": "value",
	"propertyB" "anotherValue"
}
```

## /state/modify
Params:
```json
{
	"collection": "collectionName",
	"instance": "specific_id",
	"changes": [
		{
			"name": "setInstanceProperties",
			"params": {
				"a": "yetAnotherValue"
			}
		}
	]
}
```
Response:
```json
{
	"instance": {
		"_id": "specific_id",
		"propertyA": "yetAnotherValue",
		"propertyB" "anotherValue"
	}
}
```