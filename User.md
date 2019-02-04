User model provides basic data about user and methods for user operations.

In most cases, user is used in event handling function as user parameter, but if you need to create user object manualy, then you can:
```javascript
let user = new cms.User(messenger_id)
await user.loadOrCreate()
```

## Basic methods
### `async loadOrCreate()`
If for passed messenger id no user exists in database creates user and loads it's data, otherwise just loads data.

### `async removeFromDatabase()`
Removes all data of user from database.


## Channels methods
User model can edit user labels on facebook server and sync them with local database to provide needed data to Broadcast module, which is based on Broadcast API. Whern channel is created and synced with server, folowing User model methods can be used.

### `async addToChannel(name)`
Adds user to channel (adds label to user on facebook server) and saving information about label and user to Powerbot database

### `async removeFromChannel(name)`
Removes label from user on server and data from database.

### `async syncChannelsWithRemote()`
Synchronizing status of facebook server with local database data.

## Moderator chat
Moderator chat module provides list of users waiting for contact with human. It's also locking and unlocking bot responses for certain users. Following methods are used to control this module.

### `async enableModeratorChat()`
Enables moderator chat (blocks bot responses) for user.

### `async disableModeratorChat()`
Disables moderator chat (unblocks bot responses) for user.

### `async disableModeratorChatWithId(id)`
As above methods uses `messenger_id` passed to `new User` constructor, this methods gives option to disable moderator chat with user database id.

## Database store methods
Powerbot CMS provides you simple database user-scoped data store

### `async getDbKey(key, detailed)`
Returns data stored under name of key from database.

#### `detailed` argument
As key in database stores information about last_update it's JSON. If detailed is passed with `true` value method returns full object, otherwise only stored data is returned.

### `async setDbKey(key, value)`
Saves passed value uder the key name. If row with pased key already exists then value is updated.

### `async removeDbKey(key)`
Removes data stored as `key`.

## Cache store methods
Powerbot CMS provides also simple cache (redis) user-scoped data store.

### `async getCacheKey(key)`
Returns data stored under name of key from redis instance.

### `async setCacheKey(key, value, expiration)`
Saves value under `key` name. Expiration time should be `integer` seconds. If no expiration passed, key has no default expiration.

### `async removeCacheKey(key)`
Remove data under `key` name from redis instance.