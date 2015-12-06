Currently, platforms only serve to authenticate users.
In the future, they'll include support for things like external entitlements, consumables etc.

You can change the active platform for a metagame instance by modifying the `platform` config property:

```javascript
module.exports = {
	...
	platform: '/path/to/myplatform',
	...
```

Here's the contents of myplatform.js, a custom platform class that queries a web service for user info based on a client token.
```javascript
module.exports = function*(loader)
{
	class MyPlatform extends loader.Platforms
	{
		*authenticate(req)
		{
			const userToken = req.params.token
			const myUserData = yield doAnHttpRequest('https://myplatform.com/userinfo?token=' + userToken)
			return {
				id: myUserData.somePermanentID,
				platformData: { displayName: myUserData.someTransientName },
				privileges: [],
			}
		}
	}
	
	return MyPlatform
}
```