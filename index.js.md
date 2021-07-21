
```
import React from 'react';
import ReactDOM from 'react-dom';
import App from "./App.js";
```
These are importing the react stuff
***
```
ReactDOM.render(
  <React.StrictMode>
    <App location={window.history}/>
  </React.StrictMode>,
  document.getElementById('root')
);
```
`ReactDom.render(` tells us to render the page

`React.StrictMode` basically just forces us to use better javascript.

`<App />` renders app.js

`location={window.history}` I don't think it's necessary but in theory it re-renders everything on URL change. in practice it is useless.