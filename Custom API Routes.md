While creating own views and components in CMS you will probably need to create own API routes.

## Creating custom API route
1. Create route in `cms/api_routes.js`
```javascript
// If you don't want to authorize user on your route, than omit auth.authenticate() param.
router.get('/my-route', auth.authenticate(), async (req, res) => {
  api.myRouteHandler(req, res) // Body function can be here, but it's better to keep it in the other file
})
```

2. Create and export function in `cms/api.js`
```javascript
function myRouteHandler(req, res){
  res.send('Response')
}
...

module.exports = {
    ...,
    myRouteHandler
}
```

3. Your route is now available at `/custom_api/my-route`