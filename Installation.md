# Installation
To create project with Powerbot CMS use Powerbot CLI.

1. Install Powerbot CLI
```bash
npm i -g maxtomczyk/powerbot-cli
```

2. Initialize project
```bash
powerbot init my_project 1.0.0
```

3. Write your database config in config/config.js
```javascript
config.database.host = process.env.DB_HOST || 'your_host'
config.database.user = process.env.DB_USER || 'your_username'
config.database.password = process.env.DB_PASSWORD || 'your_password'
config.database.name = process.env.DB_NAME || 'your_db_name'
```

4. Initialize database
```bash
powerbot database setup
```

5. Other config

To start your bot you need to provide following keys in config/config.js:
```javascript
config.facebook.access_token = process.env.FB_ACCESS || 'your_fb_access_token'
```


6. Starting development servers
```javascript
powerbot dev bot //For bot development
```

```javascript
powerbot dev cms //For CMS views and components development
```