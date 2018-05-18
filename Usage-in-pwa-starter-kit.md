This guide will try to go step by step on how to use `helium-animated-pages` in [`pwa-starter-kit`](https://github.com/Polymer/pwa-starter-kit).

First you need to install `helium-animated-pages`: `npm i --save helium-animated-pages`

Then you should make the following changes to `my-app.js`:

- Add the import
```javascript
import 'helium-animated-pages/helium-animated-pages.js';
```
- Modify the `_render` method:
```javascript
// adding _animationClasses here is important
_render({appTitle, _page, _drawerOpened, _snackbarOpened, _offline, _animationClasses}) {
  return html`
  <!-- Add your animation css classes -->
  <!-- either directly -->
  <style>
    .page-fadeIn {
      animation: fadeIn .7s ease both;
    }
    @keyframes fadeIn {
      from { opacity: 0.3; }
      to { }
    }
  </style>
  <!-- or imported from another file -->
  ${FadeOut}

  <!-- other code -->

  <!-- Main content -->
  <!-- we change the main tag for our animated-pages -->
  <helium-animated-pages id="main" attrForSelected="name"
    animationClasses="${_animationClasses}"> 
    <!-- setting the animationClasses is important -->
    <!-- The attribute doesn't have to be name, it can be what you want -->
    <my-view1 class="page" name="view1"></my-view1>
    <my-view2 class="page" name="view2"></my-view2>
    <my-view3 class="page" name="view3"></my-view3>
    <my-view404 class="page" name="view404"></my-view404>
  </helium-animated-pages>

  <!-- other code -->
  `;
}
```
- Add the `_animationClasses` property and set its value in the constructor (for a guide on animationClasses value check out [this guide](https://github.com/alangdm/helium-animated-pages/wiki/API#animationclasses) or the examples in the demos)
```javascript
static get properties(){
  return {
    appTitle: String,
    _page: String,
    _drawerOpened: Boolean,
    _snackbarOpened: Boolean,
    _offline: Boolean,
    _animationClasses: Object // here it is
  };
}
constructor() {
  super();
  setPassiveTouchGestures(true);
  this._animationClasses: {
    default: {
      in: 'page-fadeIn',
      out: 'page-fadeOut'
    }
  };
}
```
- And finally add a page selection when the `_page` property changes

```javascript
_didRender(properties, changeList) {
  if ('_page' in changeList) {
    const pageTitle = properties.appTitle + ' - ' + changeList._page;
    updateMetadata({
        title: pageTitle,
        description: pageTitle
    });
    // this here
    this.shadowRoot.querySelector('#main').select(changedProps._page);
  }
}
```

And that's it, you got `helium-animated-pages` working on your pwa!