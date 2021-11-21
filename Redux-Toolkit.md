### Installing
```js
npm install redux
npm install react-redux
npm install @reduxjs/toolkit
```

<details>
<summary> React Redux </summary>

> ```index.jsx```

```js
import {createStore} from 'redux'
import {Provider} from 'react-redux'

const defaultState = {
  cash: 5
}

const cashReducer = (state = defaultState, action) => {
  
  switch (action.type) {
    case "ADD_CASH":
      return {...state, cash: state.cash + action.payload}
      
    case "GET_CASH":
      return {...state, cash: state.cash - action.payload}

    default:
      return state; 
  }
}

const customerReducer = (state = defaultState, action) => {
  
  switch (action.type) {
    case "ADD_CUSTOMER":
      return {...state, cash: state.cash + action.payload}
      
    case "GET_CUSTOMER":
      return {...state, cash: state.cash - action.payload}

    default:
      return state; 
  }
}

const store = createStore(cashReducer ); 
...

    <Provider store={store}>
      <App />
    </Provider>
```

> ```App.js```

```js
import {useDispatch, useSelector} from 'react-redux'

const App = () => {

  const dispatch = useDispatch();
  const cash = useSelector(state => state.cash);
  

  const addCash = cash => {
    dispatch({type:"ADD_CASH", payload: cash})
  }


  const getCash = cash => {
    dispatch({type: "GET_CASH", payload: cash})
  }
  
  return (
    <>
      <h1>{cash}</h1>
      <button onClick={() => addCash(1)}> + </button>
      <button onClick={() => getCash(1)}> - </button>
    </>
  )
}

export default App
```

</details>


<details>
<summary> JS Redux </summary>

```js
import { createStore } from './createStore'
import { rootReducer } from './redux/rootReducer'
...
let store = createStore(rootReducer, 0);
window.store = store;

store.dispatch({ type: 'INCREMENT' })
store.getState();
```
> ```createStore.js```

```js
export function createStore(rootReducer, initialState) {
    let state = rootReducer(initialState, { type: '__INIT__' })
    const subscribers = []

    return {
        //action={type:'INCREMENT'}
        dispatch(action) {
            state = rootReducer(state, action)
            subscribers.forEach(sub => sub())
        },
        subscribe(callback) {
            subscribers.push(callback)
        },
        getState() {
            return state;
        }
    }
}
```
> ```rootReducer.js```
```js
export function rootReducer(state, action) {
    if (action.type === 'INCREMENT') {
        return state + 1;

    } else if (action.type === 'DECREMENT') {
        return state - 1
    }
    return state;
}
```

</details>









<details>
<summary> Configuring </summary>

> ```index.js```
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

> ```reduxsetting/store.js```

```js
import {configureStore} from '@reduxjs/toolkit'; 
import counterReducer from '../Counter/counterSlice'
import myTextReducer from '../DataDesk/mytextSlice'

export default configureStore ({
    reducer: {
        counter: counterReducer, 
        mytext: myTextReducer
    }
})
```

> ```App.js```

```js
import Counter from './Counter/Counter'
import DataDesk from './DataDesk/DataDesk'

function App() {
  return (
    <div className="App">
        <Counter />
        <DataDesk /> 
    </div>
  );
}

export default App;
```

> ```counterSlice.js```

```js
import {createSlice} from '@reduxjs/toolkit'

export const counterSlice = createSlice({
    name: 'counter', //имя хранилища кот. хотим использовать
    initialState: {
        value: 0, 
        text: 'privet'
    },
    reducers: { //ф-ии, кот. доступны для данного хранилища
        increment: state => {
            state.value += 15; 
        }, 
        showConsole : state => {
            state.text = 'hello'
        }
    }

}); 

export const {increment, showConsole} = counterSlice.actions; 
export const selectCount = state => state.counter.value; 
export const selectText = state => state.counter.text; 

export default counterSlice.reducer; 
```

> ```Counter.js```

```js
import React from 'react'
import {useSelector, useDispatch} from 'react-redux'
import {
    increment, 
    selectCount, 
    selectText
} from './counterSlice'

export default function Counter(){
    const count = useSelector(selectCount); 
    const text = useSelector(selectText); 
    const dispatch = useDispatch(); 

    const buttonHandler = () => {
        dispatch( increment() )
    }

    return(
        <>
            <button onClick={buttonHandler}>+</button>
            <h2>{count}</h2>
            <h2>{text}</h2>
        </>
    )
}
```

> ```mytextSlice.js```

```js
import {createSlice} from '@reduxjs/toolkit'

export const mytextSlice = createSlice({
    name: 'mytext', //имя хранилища кот. хотим использовать
    initialState: {
        text: 'mytext data'
    },
    reducers: { //ф-ии, кот. доступны для данного хранилища
        increment: state => {
            state.text += '!'; 
        }, 
        showConsole : state => {
            state.text = 'hello, its my textslice'
        }
    }

}); 

export const {increment, showConsole} = mytextSlice.actions; 
export const selectMytext = state => state.mytext.text; 

export default mytextSlice.reducer; 
```

> ```DataDesk.js```

```js
import React from 'react'
import {useSelector, useDispatch} from 'react-redux'
import {
    selectCount, 
    selectText
} from '../Counter/counterSlice'

import {
    increment, 
    selectMytext
} from './mytextSlice'

export default function DataDesk(){
    const count = useSelector(selectCount); 
    const text = useSelector(selectText); 
    const t = useSelector(selectMytext); 

    const dispatch = useDispatch(); 

    const changeText = () => {
        dispatch( increment() )
    }

    return(
        <>
        <hr/>
        <h1>Data Desk</h1>
            <h2>{count}</h2>
            <h2>{text}</h2>
            <h2 onClick={changeText}>{t}</h2>
        </>
    )

}
```

</details>
