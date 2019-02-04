Powerbot CMS can handle attachments API upload for you.

## Sending attachment
When your attachment is named and uploaded to Facebook server you can use it from a code like this:
```javascript
await message.reply.attachment('image', await attachments.get(`hello`))
```