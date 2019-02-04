Messaging with user is based on events. In your project folder, in index.js file you can see event listeners for 2 basic events.

```javascript
const cms = require("powerbot-cms")

const postbacks = require("./postbacks")
const bot = cms.bot

bot.on("text", async (message, user, raw) => {
  try {
    await cms.utils.handleText(message, user);
  } catch (e) {
    console.error(e);
  }
})

bot.on("payload", async (message, user, raw) => {
  try {
    await postbacks(message, user);
  } catch (e) {
    console.error(e);
  }
})

cms.server.listen(process.env.PORT || 3000, () => {});
```

## Available events

| Event    | When                                                    | Parameters         |
| -------- | ------------------------------------------------------- | ------------------ |
| entry    | Emmited on each entry in received object                | entry              |
| message  | Any message received                                    | message, raw       |
| text     | Text message received (media messages in early version) | message, user, raw |
| payload  | Any payload received (button or quick reply)            | message, user, raw |
| echo     | On any message sent by bot                              | message, user, raw |
| location | Location received                                       | message, user, raw |
| image    | Image received                                          | message, user, raw |
| comment  | Someone commented a post on the connected fanpage       | comment, raw       |

## Event parameters

### `entry`
Raw enry object received with request.

### `raw`
Raw parameter is always raw message data received from facebook.

### `user`
User model based on data stored in Powerbot CMS.

### `comment` and `message`
Objects created by incredbot library. Contains most useful informations about message and `reply` object which can be used to reply to message sender. More informations [here](https://github.com/maxtomczyk/incredbot#incredbot-message-vs-raw-message)

