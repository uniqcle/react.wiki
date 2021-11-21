### Installing
```js
npm install redux
npm install react-redux
npm install @reduxjs/toolkit
```


<details>
<summary> Simple React Redux </summary>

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
<summary> Combined Redux Reducers </summary>
 
> ```index.js```

```js
import { Provider } from "react-redux";
import { store } from "./store";
...
<Provider store={store}>
  <App />
</Provider>
```

> ```/store/index.js```

```js
import { createStore, combineReducers } from "redux";
import { cashReducer } from "./cashReducer";
import { customersReducer } from "./customersReducer";
import { composeWithDevTools } from "redux-devtools-extension";

const rootReducer = combineReducers({
  cash: cashReducer,
  customers: customersReducer,
});

export const store = createStore(rootReducer, composeWithDevTools());
```

> ```/store/cashReducer.jsx```

```js
const defaultState = {
  cash: 5,
};

export const cashReducer = (state = defaultState, action) => {
  switch (action.type) {
    case "ADD_CASH":
      return { ...state, cash: state.cash + action.payload };

    case "GET_CASH":
      return { ...state, cash: state.cash - action.payload };

    default:
      return state;
  }
};
```

> ```/store/customerReducer.jsx```

```js
const defaultState = {
  customers: [],
};

const ADD_CUSTOMER = "ADD_CUSTOMER";
const REMOVE_CUSTOMER = "REMOVE_CUSTOMER";

export const customersReducer = (state = defaultState, action) => {
  switch (action.type) {
    case ADD_CUSTOMER:
      return {
        ...state,
        customers: [...state.customers, action.payload],
      };

    case REMOVE_CUSTOMER:
      return {
        ...state,
        customers: state.customers.filter(
          (customer) => customer.id !== action.payload
        ),
      };

    default:
      return state;
  }
};

export const addCustomerAction = (payload) => ({ type: ADD_CUSTOMER, payload });
export const removeCustomerAction = (payload) => ({
  type: REMOVE_CUSTOMER,
  payload,
});
```

> ```App.js```

```js
import { useDispatch, useSelector } from "react-redux";
import {
  addCustomerAction,
  removeCustomerAction,
} from "./store/customersReducer";

function App() {
  const cash = useSelector((state) => state.cash.cash);
  const customers = useSelector((state) => state.customers.customers);
  const dispatch = useDispatch();

  const getCash = (cash) => {
    dispatch({ type: "GET_CASH", payload: cash });
  };
  const addCash = (cash) => {
    dispatch({ type: "ADD_CASH", payload: cash });
  };

  const addCustomer = (name) => {
    const customer = {
      name,
      id: Date.now(),
    };
    dispatch(addCustomerAction(customer));
  };

  const removeCustomer = (customer) => {
    console.log(customer);
    dispatch(removeCustomerAction(customer.id));
  };

  return (
    <div className="App">
      <h3>${cash}</h3>
      <div>
        {customers.length > 0 ? (
          <div>
            {customers.map((customer) => (
              <div key={customer.id} onClick={() => removeCustomer(customer)}>
                {customer.name}
              </div>
            ))}
          </div>
        ) : (
          <div>There are no customers.</div>
        )}

        <button onClick={() => addCash(1)}> + </button>
        <button onClick={() => getCash(1)}> - </button>

        <button onClick={() => addCustomer(prompt())}>ADD CUSTOMER</button>
      </div>
    </div>
  );
}

export default App;
```


</details>






### ```@reduxjs/toolkit```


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



### installing Redux DevTools 

```
npm i redux-devtools-extension
Chrome Extenstion Redux DevTools
```
```js
import { composeWithDevTools } from 'redux-devtools-extension';
...
export const store = createStore(rootReducer, composeWithDevTools() );
```

