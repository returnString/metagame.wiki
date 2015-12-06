The auth service delegates to a platform-specific authentication method.

The platform takes an auth request and tells metagame the user's:
- user ID: permament identifier, like a numeric Steam ID
- platform-specific data: changeable data, like a display name/gamertag
- privileges

# API
## /auth/login
Params:
```json
{
	// varies depending on the platform
}
```

Response:
```json
{
	"ok": "true"
}
```

## /auth/logout
Params: none

Response:
```json
{
	"ok": "true"
}
```