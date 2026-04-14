  - [Состояние в redux. Базовое понимание](https://github.com/uniqcle/JavaScript/wiki/store.-redux#%D1%81%D0%BE%D1%81%D1%82%D0%BE%D1%8F%D0%BD%D0%B8%D0%B5-%D0%B2-redux-%D0%B1%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B5-%D0%BF%D0%BE%D0%BD%D0%B8%D0%BC%D0%B0%D0%BD%D0%B8%D0%B5)
  - [Объединение reducer‐ов](https://github.com/uniqcle/JavaScript/wiki/store.-redux#%D0%BE%D0%B1%D1%8A%D0%B5%D0%B4%D0%B8%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-reducer%D0%BE%D0%B2)
  - [редактирование reducer'ов](https://github.com/uniqcle/JavaScript/wiki/store.-redux#%D1%80%D0%B5%D0%B4%D0%B0%D0%BA%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-reducer%D0%BE%D0%B2)
  - [отдельные ф‐ии action](https://github.com/uniqcle/JavaScript/wiki/store.-redux#%D0%BE%D1%82%D0%B4%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%84%D0%B8%D0%B8-action)
  - [Асинх. Redux‐thunk, applyMiddlwere](https://github.com/uniqcle/JavaScript/wiki/store.-redux#%D0%B0%D1%81%D0%B8%D0%BD%D1%85-reduxthunk-applymiddlwere)

### Состояние в redux. Базовое понимание

> ```index.jsx```

```js
import { createStore } from 'redux'
import { Provider } from 'react-redux'

//1. Default state
const defaultState = {
    counter: 1
}

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
const reducer = (state = defaultState, action) => {

    switch (action.type) {
        case 'INCREASE':
            return { ...state, counter: state.counter + action.payload }
        case 'DECREASE':
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}

//3. Создаем store
const store = createStore(reducer);

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
```

> ```App.js```

```js
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => state.counter)
  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>
...
```

<details>
<summary> полный код </summary>

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { createStore } from 'redux'
import { Provider } from 'react-redux'
import { store } from './store'


const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
);
```

> ```App.jsx```

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

import { counterIncreaseAction, counterDecreaseAction } from './store/counterReducer';
import { addUserAction, deleteUserAction, addManyUsersAction } from './store/usersReducer';
import { addPostAction } from './store/postReducer';

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    return state.count.counter
  })
  const users = useSelector(state => state.users.users)
  const posts = useSelector(state => state.posts.posts)

  const dispatch = useDispatch();

  const increase = (value) => {
    //dispatch({ type: 'INCREASE', payload: value })
    dispatch(counterIncreaseAction(value))
  };

  const decrease = (value) => {
    //dispatch({ type: 'DECREASE', payload: value })
    dispatch(counterDecreaseAction(value))
  };


  /* users */
  const deleteUser = (id) => {
    dispatch(deleteUserAction(id))
  }

  const showUsers = () => {
    return users.map(user => {
      return (
        <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
      )
    })
  }

  const addUser = (name) => {
    const user = {
      name: name,
      id: Date.now()
    }
    dispatch(addUserAction(user))
  }

  //должна вернуть ф-ию с асснхронным кодом
  // и внутри нее будет вызван dispatch, кот. добавит данные в стейт. 
  const fetchUsers = () => {
    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users')
        .then(res => {
          return res.json()
        })
        .then(data => dispatch(addManyUsersAction(data)))
    }
  }

  /* posts */
  const addPosts = () => {
    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/posts/1')
        .then(result => result.json())
        .then(data => dispatch(addPostAction(data)))
    }
  }

  const showPosts = () => {
    return posts.map(post => {
      return <div key={post.id}>{post.title}</div>
    })
  }

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>

      <hr />

      <button onClick={() => { addUser(prompt()) }}>Добавить пользователя</button>
      <button onClick={() => { dispatch(fetchUsers()) }}>Добавить пользователей из БД</button>

      {users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}

      <hr />

      <button onClick={() => { dispatch(addPosts()) }}> Получить пост </button>

      {posts.length > 0 ? showPosts() : <div>Нет постов</div>}

    </div>
  );
}

export default App;
```

> ```counterReducer.js```

```js
//1. Default state
const defaultState = {
    counter: 1
}

const INCREASE = 'INCREASE';
const DECREASE = 'DECREASE'

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
export const counterReducer = (state = defaultState, action) => {

    switch (action.type) {
        case INCREASE:
            return { ...state, counter: state.counter + action.payload }
        case DECREASE:
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}

export const counterIncreaseAction = (value) => {
    return {
        type: INCREASE, payload: value
    }
}

export const counterDecreaseAction = (value) => {
    return {
        type: DECREASE, payload: value
    }
}
```

> ```usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

// переписываем в константы
const ADD_USER = 'ADD_USER';
const DELETE_USER = 'DELETE_USER';
const ADD_MANY_USERS = 'ADD_MANY_USERS'

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case DELETE_USER:
            return {
                ...state,
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }

        case ADD_USER:
            return {
                ...state,
                users: [...state.users, action.payload]
            }

case ADD_MANY_USERS:
    return {
        ...state, users: [...state.users, ...action.payload]
    }

        default:
            return state;
    }
}

// отдельные ф-ии для action'ов,
// кот. будут возвращать объект сразу с объектом нужного action
// для того чтобы не вызывать dispatch({ type: 'DELETE_USER', payload: id })
export const addUserAction = (payload) => {
    return {
        type: ADD_USER, payload
    }
}

export const deleteUserAction = (payload) => {
    return {
        type: DELETE_USER, payload
    }
}

export const addManyUsersAction = (payload) => {
    return {
        type: ADD_MANY_USERS, payload
    }
}
```

> ```store/index.js```

```js
import { applyMiddleware, combineReducers, createStore } from 'redux'
import thunk from 'redux-thunk'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'
import { postReducer } from './postReducer'
import { composeWithDevTools } from 'redux-devtools-extension'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer,
    posts: postReducer
})

//export const store = createStore(rootReducer, applyMiddleware(thunk))
export const store = createStore(rootReducer, composeWithDevTools(applyMiddleware(thunk)))
```

</details>

### Объединение reducer‐ов

<details>
<summary> src/store/counterReducer.js </summary>

```js
//1. Default state
const defaultState = {
    counter: 1
}

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
export const counterReducer = (state = defaultState, action) => {

    switch (action.type) {
        case 'INCREASE':
            return { ...state, counter: state.counter + action.payload }
        case 'DECREASE':
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}
```

</details>

<details>
<summary> src/store/usersReducer.js </summary>

```js
const defaultState = {
    users: []
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        default:
            return state;
    }
}
```

</details>

<details>
<summary> src/store/index.js </summary>

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer)
```

</details>

<details>
<summary> src/index.js </summary>

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { createStore } from 'redux'
import { Provider } from 'react-redux'
import { store } from './store'

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
);
```

</details>

<details>
<summary> src/App.js </summary>

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    console.log(state)
    return state.count.counter
  })
  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>
    </div>
  );
}

export default App;
```

</details>

### редактирование reducer'ов

### Удаление

> ```App.js```

```js
const users = useSelector(state => state.users.users)
...
const deleteUser = (id) => {
  dispatch({ type: 'DELETE_USER', payload: id })
}

const showUsers = () => {
  return users.map(user => {
    return (
      <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
    )
  })
}

...
{users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}
```

> ```userReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case 'DELETE_USER': 
            return {
                ...state, 
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }
        default:
            return state;
    }
}
```

<details>
<summary> полный код </summary> 

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { createStore } from 'redux'
import { Provider } from 'react-redux'
import { store } from './store'


const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
);
```

> ```App.js```

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    return state.count.counter
  })
  const users = useSelector(state => state.users.users)

  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };

const deleteUser = (id) => {
  dispatch({ type: 'DELETE_USER', payload: id })
}

const showUsers = () => {
  return users.map(user => {
    return (
      <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
    )
  })
}

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>

      <hr />

      {users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}

    </div>
  );
}

export default App;
```

> ```store/counterReducer.js```

```js
//1. Default state
const defaultState = {
    counter: 1
}

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
export const counterReducer = (state = defaultState, action) => {

    switch (action.type) {
        case 'INCREASE':
            return { ...state, counter: state.counter + action.payload }
        case 'DECREASE':
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}
```

> ```store/usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case 'DELETE_USER': 
            return {
                ...state, 
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }
        default:
            return state;
    }
}
```

> ```store/index.js```

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'
import { composeWithDevTools } from 'redux-devtools-extension'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer, composeWithDevTools())
```

</details>

### Добавление

> ```App.js```

```js
const addUser = (name) => {
    const user = {
      name: name,
      id: Date.now()
    }
    dispatch({ type: 'ADD_USER', payload: user })
  }
...
<button onClick={() => { addUser(prompt()) }}>Добавить пользователя</button>
```

> ```usersReducer.js```

```js
export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
    ...
        case 'ADD_USER':
            return {
                ...state,
                users: [...state.users, action.payload]
            }
        default:
            return state;
    }
}
```

<details>
<summary> полный код </summary> 

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { createStore } from 'redux'
import { Provider } from 'react-redux'
import { store } from './store'


const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
);
```

> ```App.js```

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    return state.count.counter
  })
  const users = useSelector(state => state.users.users)

  const dispatch = useDispatch();

  const increase = (value) => {
    dispatch({ type: 'INCREASE', payload: value })
  };

  const decrease = (value) => {
    dispatch({ type: 'DECREASE', payload: value })
  };


  /* users */

  const deleteUser = (id) => {
    dispatch({ type: 'DELETE_USER', payload: id })
  }

  const showUsers = () => {
    return users.map(user => {
      return (
        <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
      )
    })
  }

  const addUser = (name) => {
    const user = {
      name: name,
      id: Date.now()
    }
    dispatch({ type: 'ADD_USER', payload: user })
  }

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>

      <hr />

      <button onClick={() => { addUser(prompt()) }}>Добавить пользователя</button>

      {users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}

    </div>
  );
}

export default App;
```

> ```counterReducer.js```

```js
//1. Default state
const defaultState = {
    counter: 1
}

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
export const counterReducer = (state = defaultState, action) => {

    switch (action.type) {
        case 'INCREASE':
            return { ...state, counter: state.counter + action.payload }
        case 'DECREASE':
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}
```

> ```usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case 'DELETE_USER':
            return {
                ...state,
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }

        case 'ADD_USER':
            return {
                ...state,
                users: [...state.users, action.payload]
            }
        default:
            return state;
    }
}
```

> ```store/index.js```

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'
import { composeWithDevTools } from 'redux-devtools-extension'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer, composeWithDevTools())
```

</details>

### отдельные ф‐ии action

> ```usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

// переписываем в константы
const ADD_USER = 'ADD_USER';
const DELETE_USER = 'DELETE_USER';

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case DELETE_USER:
            return {
                ...state,
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }

        case ADD_USER:
            return {
                ...state,
                users: [...state.users, action.payload]
            }
        default:
            return state;
    }
}

// отдельные ф-ии для action'ов,
// кот. будут возвращать объект сразу с объектом нужного action
// для того чтобы не вызывать dispatch({ type: 'DELETE_USER', payload: id })
export const addUserAction = (payload) => {
    return {
        type: ADD_USER, payload
    }
}

export const deleteUserAction = (payload) => {
    return {
        type: DELETE_USER, payload
    }
}
```

> ```App.js```

```js
import { addUserAction, deleteUserAction } from './store/usersReducer';
...
const addUser = (name) => {
  const user = {
    name: name,
    id: Date.now()
  }
  // dispatch({ type: 'ADD_USER', payload: user })
  dispatch(addUserAction(user))
}
	
const deleteUser = (id) => {
  // dispatch({ type: 'DELETE_USER', payload: id })
  dispatch(deleteUserAction(id))
}
```

<details>
<summary> пробный код </summary>

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';
import { createStore } from 'redux'
import { Provider } from 'react-redux'
import { store } from './store'


const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

    <Provider store={store}>
        <App />
    </Provider>
);
```

> ```App.js```

```js
import { useState } from 'react';
import './App.css';
import { useDispatch, useSelector } from 'react-redux'

import { counterIncreaseAction, counterDecreaseAction } from './store/counterReducer';
import { addUserAction, deleteUserAction } from './store/usersReducer';

function App() {
  // Достаем из состояние приложеня state.counter
  const counter = useSelector(state => {
    return state.count.counter
  })
  const users = useSelector(state => state.users.users)

  const dispatch = useDispatch();

  const increase = (value) => {
    //dispatch({ type: 'INCREASE', payload: value })
    dispatch(counterIncreaseAction(value))
  };

  const decrease = (value) => {
    //dispatch({ type: 'DECREASE', payload: value })
    dispatch(counterDecreaseAction(value))
  };


  /* users */

  const deleteUser = (id) => {
    dispatch(deleteUserAction(id))
  }

  const showUsers = () => {
    return users.map(user => {
      return (
        <div key={user.id} onClick={() => { deleteUser(user.id) }}>{user.name}</div>
      )
    })
  }

  const addUser = (name) => {
    const user = {
      name: name,
      id: Date.now()
    }
    dispatch(addUserAction(user))
  }

  return (
    <div className='App'>
      <h1>{counter}</h1>
      <button onClick={() => decrease(Number(prompt()))}>Уменьшить</button>
      <button onClick={() => increase(Number(prompt()))}>Увеличить</button>

      <hr />

      <button onClick={() => { addUser(prompt()) }}>Добавить пользователя</button>

      {users.length > 0 ? showUsers() : <h3>Нет пользователей</h3>}

    </div>
  );
}

export default App;
```

> ```counterReducer.js```

```js
//1. Default state
const defaultState = {
    counter: 1
}

const INCREASE = 'INCREASE';
const DECREASE = 'DECREASE'

//2. Ф-ия reducer. Ф-ия, кот. меняет объект состояния. 
// state - состояние
// action = {type: 'название действия', payload: 'к-л данные'} то действие, кот. хотим совершить
export const counterReducer = (state = defaultState, action) => {

    switch (action.type) {
        case INCREASE:
            return { ...state, counter: state.counter + action.payload }
        case DECREASE:
            return { ...state, counter: state.counter - action.payload }
        default:
            return state
    }
}

export const counterIncreaseAction = (value) => {
    return {
        type: INCREASE, payload: value
    }
}

export const counterDecreaseAction = (value) => {
    return {
        type: DECREASE, payload: value
    }
}
```

> ```usersReducer.js```

```js
const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

// переписываем в константы
const ADD_USER = 'ADD_USER';
const DELETE_USER = 'DELETE_USER';

export const usersReducer = (state = defaultState, action) => {
    switch (action.type) {
        case DELETE_USER:
            return {
                ...state,
                users: [...state.users.filter(user => {
                    return user.id !== action.payload
                })]
            }

        case ADD_USER:
            return {
                ...state,
                users: [...state.users, action.payload]
            }
        default:
            return state;
    }
}

// отдельные ф-ии для action'ов,
// кот. будут возвращать объект сразу с объектом нужного action
// для того чтобы не вызывать dispatch({ type: 'DELETE_USER', payload: id })
export const addUserAction = (payload) => {
    return {
        type: ADD_USER, payload
    }
}

export const deleteUserAction = (payload) => {
    return {
        type: DELETE_USER, payload
    }
}
```

> ```store/index.js```

```js
import { combineReducers, createStore } from 'redux'
import { counterReducer } from './counterReducer'
import { usersReducer } from './usersReducer'
import { composeWithDevTools } from 'redux-devtools-extension'

const rootReducer = combineReducers({
    count: counterReducer,
    users: usersReducer
})

export const store = createStore(rootReducer, composeWithDevTools())
```

</details>

### Асинх. Redux‐thunk, applyMiddlwere

```Redux-thunk``` необходим для того чтобы выполнять ассинхр. ф-ии. 

> ```App.jsx```

```js
import { ..., addManyUsersAction } from './store/usersReducer';

{/*должна вернуть ф-ию с асснхронным кодом
и внутри нее будет вызван dispatch, кот. добавит данные в стейт.*/ }
const fetchUsers = () => {
  return function (dispatch) {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(res => {
        return res.json()
      })
      .then(data => dispatch(addManyUsersAction(data)))
  }
}

{/* диспатч ф-ии, кот. возвращает ф-ию, в кот. запущен диспатч в стейт */}
<button onClick={() => { dispatch(fetchUsers()) }}>Добавить пользователей из БД</button>
```

> ```usersReducer.js```

```js
const ADD_MANY_USERS = 'ADD_MANY_USERS'
...
case ADD_MANY_USERS:
    return {
        ...state, users: [...state.users, ...action.payload]
}
...
export const addManyUsersAction = (payload) => {
    return {
        type: ADD_MANY_USERS, payload
    }
}
```

> ```store/index.js```

```npm i redux-thunk```

```js
import { applyMiddleware, ...} from 'redux'
import thunk from 'redux-thunk'
...
export const store = createStore(rootReducer, composeWithDevTools(applyMiddleware(thunk)))
```