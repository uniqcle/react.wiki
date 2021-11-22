### Simple React Redux  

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


<details>
<summary> Async Redux thunk </summary> 

> ```index.js```

```js
...
import { Provider } from "react-redux";
import { store } from "./store";

ReactDOM.render(
  <React.StrictMode>
    
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>,
  document.getElementById("root")
);
```

> ```/store/index.js```

```js
import { createStore, combineReducers, applyMiddleware } from "redux";
import { cashReducer } from "./cashReducer";
import { customersReducer } from "./customersReducer";
import { composeWithDevTools } from "redux-devtools-extension";
import thunk from "redux-thunk";

const rootReducer = combineReducers({
  cash: cashReducer,
  customers: customersReducer,
});

export const store = createStore(
  rootReducer,
  composeWithDevTools(applyMiddleware(thunk))
);
```

> ```customerReducer.js```

```js
const defaultState = {
  customers: [],
};

const ADD_CUSTOMER = "ADD_CUSTOMER";
const REMOVE_CUSTOMER = "REMOVE_CUSTOMER";
const ADD_MANY_CUSTOMERS = "ADD_MANY_CUSTOMERS";

export const customersReducer = (state = defaultState, action) => {
  switch (action.type) {
    case ADD_MANY_CUSTOMERS:
      return {
        ...state,
        customers: [...state.customers, ...action.payload],
      };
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

export const addManyCustomersAction = (payload) => ({
  type: ADD_MANY_CUSTOMERS,
  payload,
});
export const addCustomerAction = (payload) => ({ type: ADD_CUSTOMER, payload });
export const removeCustomerAction = (payload) => ({
  type: REMOVE_CUSTOMER,
  payload,
});
```

> ```/asyncActions/customers.js```

```js
import { addManyCustomersAction } from "../store/customersReducer";

export const fetchCustomers = () => {
  return (dispatch) => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => response.json())
      .then((json) => dispatch(addManyCustomersAction(json)));
  };
};
```

> ```App.js```

```js
import { useDispatch, useSelector } from "react-redux";
import { fetchCustomers } from "./asyncActions/customers";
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
        <button onClick={() => dispatch(fetchCustomers())}>
          ADD MANY CUSTOMERS
        </button>
      </div>
    </div>
  );
}

export default App;
```

</details>
