This guide will try to go step by step on how to use `helium-animated-pages` in [`pwa-starter-kit`](https://github.com/Polymer/pwa-starter-kit).

First you need to install `helium-animated-pages`: `npm i --save helium-animated-pages`

Then you should make the following changes to `my-app.js`:

- Add the import
```javascript
import 'helium-animated-pages/helium-animated-pages.js';
```
- Modify the `render` method:
```javascript
// adding _animationClasses here is important
render() {
  return html`
  <!-- other code -->

  <!-- Main content -->
  <!-- we change the main tag for our animated-pages -->
  <helium-animated-pages selected="${this._page}" attrForSelected="name"
    .animationClasses="${this._animationClasses}"> 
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
    appTitle: { type: String },
    _page: { type: String },
    _drawerOpened: { type: Boolean },
    _snackbarOpened: { type: Boolean },
    _offline: { type: Boolean },
    _animationClasses: { type: Object } // here it is
  };
}

static get styles() {
  return [
    css`
      /*this would be the components usual css*/
      /*you could add your animation classes here*/
      .page-fadeIn {
        animation: fadeIn .7s ease both;
      }
      @keyframes fadeIn {
        from { opacity: 0.3; }
        to { }
      }
    `,
    FadeOut,
  ];
  // or add imported css animations to your styles array like above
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
And that's it, you got `helium-animated-pages` working on your pwa!