Messages creation and sending is based on [incredbot](https://github.com/maxtomczyk/incredbot) library. You can use all methods listed in docs of incredbot project to create and send messages.

## Accesing incredbot instance

```javascript
const cms = require("powerbot-cms");
const incredbot = cms.incredbot;

// Now you can use all incredbot modules
```

## CMS Messages

Since all messages are stored in CMS format we need to use getter to use them.

```javascript
bot.on('text', async (message, user) => {
  try {
    const m = await cms.messages.get('regulations', user)
    await message.reply.raw(m)
  } catch (e) {
    console.error(e)
  }
})
```

In above example `cms.messages.get()` function is invoked with 2 arguments: name and user. User object is needed to choose right language of message and fill message template with user data.

## Message templating
When creating the message with CMS and a message's type is other than JSON you can use some expressions to use data passed with user object.

#### `{property}`
This expression will be replaced with property from passed user object. `{property}` will be replaced with string stored in `user.property`. You can add some properties to user object if you want to render them in message.

##### Example message
```
Hi {first_name}! Your last name is {last_name}.
```


#### `(((male_alternative|female_alterative)))`
This expression will be replaced with one of passed alternatives. First string is use for male gender, second for female. If user's gender is undefined Powerbot will use default gender decalred in config.js file.

###### Example message
```javascript
You are a (((boy|girl)))!
```