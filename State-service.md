The state service stores collections of objects, where each collection has a list of allowed state changes.
These changes are written as normal Javascript functions that are applied atomically to instances.
They support restrictions on who can apply them, failure cases (eg 'not enough money' for a shop purchase state change)
and can be used to model anything from secure player inventories to world state.

Collections can also advertise general information; a user collection might want to advertise
the list of available items to purchase, along with their prices.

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