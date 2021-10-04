### Installing
```js
npm install redux
npm install react-redux
npm install @reduxjs/toolkit
```

### Configuring

> index.js
```js
import store from './reduxsettings/store'
import {Provider} from 'react-redux' //Показывает кому из компонентов давать доступ

ReactDOM.render(
  <React.StrictMode>
    <Provider store={store}>  
    <App />
    </Provider>
  </React.StrictMode>,
  document.getElementById('root')
);
```