Services are the most important component in metagame. They define the commands that clients can actually request. Whilst metagame ships with some stock services, you can build your own without modifying the core project. The stock services don't get any special treatment; anything they do can also be done in your custom service!

This is a simple example of a loading a calculator service that adds two numbers together on request.

To load a new service, just add its file path to your config file, in the services section.
Paths can be absolute, or relative to metagame's working dir.

```javascript
module.exports = {
	...
	services: [
		'services/auth',
		'services/state',
		'services/system',
		'/some/long/file/path/calculatorservice',
	],
	...
```

Here's the contents of calculatorservice.js:
```javascript
module.exports = function*(loader)
{
	class CalculatorService extends loader.Service
	{
		// the possible errors this service can return
		// they'll be prefixed with the service name, eg 'calculator/missingSide'
		get serviceErrors() { return [
			'missingSide',
		]}
		
		// do async initialisation here
		// good for creating DB connections, loading files into memory etc
		*init()
		{
			// services have some DB helpers included
			// they load connection params from the specified name in the 'redis' and 'mongo' config sections
			this.mongo = yield this.createMongoConnection('calculator')
			this.redis = yield this.createRedisConnection('calculator')
		}
		
		// this is a middleware function; it gets executed *before* the route itself
		// if a middleware function returns something, then we stop and send that data to the client
		// if a middleware function returns nothing, the request carries on as normal
		*requireLeftAndRight(request)
		{
			if (!request.params.lhs || !request.params.rhs)
			{
				// this error will be shown to the client as:
				// { error: { name: 'calculator/missingSide' } }
				return this.errors.missingSide()
			}
		}
		
		// tell the metagame router what commands to expose
		// each route is an array consisting of the name, function to call and any middleware to call before it
		// middleware are called in the order they're defined here
		getRoutes()
		{
			return [
				// this command will be exposed as '/calculator/add'
				// it will reject unauthenticated users and requests that don't contain lhs and rhs params
				[ 'add', this.add, [ this.authenticated, this.requireLeftAndRight ] ],	
			]	
		}
		
		*add(request)
		{
			// this is what the client will see; the whole response will look something like:
			// { data: { result: <x> } }
			return { result: request.params.lhs + request.params.rhs }
		}
	}
	
	return CalculatorService
}
```