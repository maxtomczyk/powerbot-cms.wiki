You can create custom views and components. It's can be achived by running powerbot-cli commands.

## Creating custom view
1. Create view file with CLI
```bash
powerbot create view CustomView
```
2. Add route in `cms/vue_router.js` file
```javascript
import CustomView from '@/views/CustomView'

export default new Router({
  routes: [
    ...
    {
        path: '/custom-view',
        name: 'CustomView',
        component: CustomView,
        beforeEnter: Guard.auth // Or Guard.guest if you don't want to authenticate user on this view
    }
    ...
```

3. Add menu link in `cms/CustomRoutes.js`

```javascript
export default [
  {
    name: 'Custom View',
    icon: 'user',
    route: '/custom-view'
  }]
```

## Creating custom component
1. Create component file with CLI
```javascript
powerbot create component CustomComponent
```

2. Register component in `cms/main.js`
```javascript
import CustomComponent from '@/components/CustomComponent'
Vue.component('custom-component', CustomComponent)
```

## IMPORTANT!
All customs elements aren't built. It means that you have to run webpack dev server to develop them. To start webpack dev server you can run `powerbot dev cms` command. After deploying code with custom elements build is trigerred as postinstall script.