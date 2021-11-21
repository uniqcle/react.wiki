>  Installing

```js
npm install redux
npm install react-redux
npm install @reduxjs/toolkit
```

> installing Redux DevTools 

```
npm i redux-devtools-extension
Chrome Extenstion Redux DevTools
```
```js
import { composeWithDevTools } from 'redux-devtools-extension';
...
export const store = createStore(rootReducer, composeWithDevTools() );
```

