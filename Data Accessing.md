All data used by Powerbot CMS is stored in PostgreSQL database and redis instance (if provided).

## Accesing data from database
Powerbot CMS uses Knex to communicate with database. You can use it as property of `cms` obejct.
```javascript
const cms = require('powerbot-cms')
const users = await cms.knex('users')
```

## Accessing data from cache
Data from cache can be accessed similar way. Also, redis exported from Powerbot CMS uses promisify util, so methods like `getAsync()` are available.
```javascript
const cms = require('powerbot-cms')
const cacheKey = await cms.redis.getAsync('cache-key')
```