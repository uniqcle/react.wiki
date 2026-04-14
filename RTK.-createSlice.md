```npm i @reduxjs/toolkit```

> ```reduxToolkitSlice\tableNameReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit'

const tableNameSlice = createSlice({
    name: 'tableName',
    initialState: {
        tableName: ''
    },
    reducers: {
        setTableNameAction(state, action) {
            state.tableName = action.payload
        }
    }
})

export default tableNameSlice.reducer;
export const { setTableNameAction } = tableNameSlice.actions; 
```

> ```reduxToolkitSlice\usersReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const usersSlice = createSlice({
    name: 'users',
    initialState: {
        users: []
    },
    reducers: {
        getUsersAction(state, action) {
            state.users = [...state.users, ...action.payload]
        },

        addUserAction(state, action) {
            state.users.push(action.payload)
        },

        deleteUserAction(state, action) {
            const index = state.users.findIndex(user => user.id === action.payload)
            state.users.splice(index, 1)
        }
    }
})

export default usersSlice.reducer;
export const { getUsersAction, addUserAction, deleteUserAction } = usersSlice.actions;
```

> ```reduxToolkitSlice\index.js```

```js
import { combineReducers, configureStore } from '@reduxjs/toolkit';
import tableNameReducer from './tableNameReducer';
import usersReducer from './usersReducer'

const rootReducer = combineReducers({
    tableName: tableNameReducer,
    users: usersReducer
})

export const store = configureStore({
    reducer: rootReducer
})
```

> ```index.js```

```js
...
import { Provider } from 'react-redux';
import { store } from './reduxToolkitSlice'

import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

  <Provider store={store}>
    <App />
  </Provider>
```

> ```App.js```

```js
...

import { useDispatch, useSelector } from 'react-redux';
import { setTableNameAction } from './reduxToolkitSlice/tableNameReducer'
import { getUsersAction, addUserAction, deleteUserAction } from './reduxToolkitSlice/usersReducer'

function App() {
  const dispatch = useDispatch();

  /* table name */
  const tableName = useSelector(state => {
    return state.tableName.tableName
  })

  const setTableName = (name) => {
    dispatch(setTableNameAction(name))
  }

  /* users */
  const users = useSelector(state => state.users.users)

  const getUsers = (e) => {
    e.preventDefault();
    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users')
        .then(res => {
          return res.json()
        })
        .then(data => dispatch(getUsersAction(data)))
    }
  }

  const addUser = (e) => {
    e.preventDefault();

    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users/1')
        .then(res => {
          return res.json()
        })
        .then(data => {
          const user = {
            ...data,
            id: Date.now()
          }
          dispatch(addUserAction(user))
        })
    }
  }

  const deleteUser = (id) => {
    dispatch(deleteUserAction(id))
  }


  return (
    <>

      <div className="container">
        <Router>
          <Nav />

          <div className="App">
            <Routes>
              <Route path="/" element={<Main
                tableName={tableName}
                setTableName={setTableName}
                getUsers={getUsers}
                addUser={addUser}
              />} />
              <Route path="/table" element={
                <Table
                  tableName={tableName}
                  users={users}
                  deleteUser={deleteUser}
                />} />

            </Routes>
          </div>
        </Router>
...
```

> ```Main.js```

```js
...
const Main = ({ tableName, setTableName, getUsers, addUser }) => {
    const dispatch = useDispatch();

    return (<>
        <form >

            <div className="mb-3">
                <label htmlFor="exampleInputEmail1" className="form-label">Название таблицы</label>
                <input onChange={e => setTableName(e.target.value)} value={tableName} type="text"
...
            <button onClick={e => dispatch(addUser(e))} className="btn btn-primary">Добавить 1 пользователя</button>
            <button onClick={e => dispatch(getUsers(e))} className="btn btn-primary">Добавить пользователей</button>
        </form>
...
```

> ```Table.js```

```js
const Table = ({ tableName, users, deleteUser }) => {
    const showUsers = () => {
        return users.map(user => {
            return (
                <tr key={user.id} onClick={() => deleteUser(user.id)}>
                    <th scope="row">1</th>
                    <td>{user.name}</td>
                    <td>{user.email}</td>
                    <td>{user.id}</td>
                </tr>
            )
        })
    }

    return (<>

        <table className="table">
            <caption>{tableName}</caption>
...
```

<details>
<summary> полный код </summary> 

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';

import { Provider } from 'react-redux';
import { store } from './reduxToolkitSlice'

import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

  <Provider store={store}>
    <App />
  </Provider>

);
```

> ```reduxToolkitSlice/tableNameReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit'

const tableNameSlice = createSlice({
    name: 'tableName',
    initialState: {
        tableName: ''
    },
    reducers: {
        setTableNameAction(state, action) {
            state.tableName = action.payload
        }
    }
})

export default tableNameSlice.reducer;
export const { setTableNameAction } = tableNameSlice.actions; 
```

> ```reduxToolkitSlice/usersReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const usersSlice = createSlice({
    name: 'users',
    initialState: {
        users: []
    },
    reducers: {
        getUsersAction(state, action) {
            state.users = [...state.users, ...action.payload]
        },

        addUserAction(state, action) {
            state.users.push(action.payload)
        },

        deleteUserAction(state, action) {
            const index = state.users.findIndex(user => user.id === action.payload)
            state.users.splice(index, 1)
        }
    }
})

export default usersSlice.reducer;
export const { getUsersAction, addUserAction, deleteUserAction } = usersSlice.actions;
```

> ```reduxToolkitSlice/countPostReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const countPostSlice = createSlice({
    name: 'countPost',
    initialState: {
        countPosts: null
    },
    reducers: {
        setCountPostsActions(state, action) {
            state.countPosts = action.payload
        }
    }
});

export default countPostSlice.reducer;
export const { setCountPostsActions } = countPostSlice.actions; 
```

> ```reduxToolkitSlice/checkInputReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const checkInputSlice = createSlice({
    name: 'checkInput',
    initialState: {
        checkInput: null
    },
    reducers: {
        setCheckInputAction(state, action) {
            state.checkInput = action.payload
        }
    }
})

export default checkInputSlice.reducer;
export const { setCheckInputAction } = checkInputSlice.actions; 
```

> ```reduxToolkitSlice/switchInputReducer.js```

```js
import { createSlice } from '@reduxjs/toolkit'

const switchInputSlice = createSlice({
    name: 'switchInput',
    initialState: {
        switchInput: null
    },
    reducers: {
        setSwitchInputAction(state, action) {
            state.switchInput = action.payload
        }
    }
})

export default switchInputSlice.reducer;
export const { setSwitchInputAction } = switchInputSlice.actions; 
```

> ```reduxToolkitSlice/index.js```

```js
import { combineReducers, configureStore } from '@reduxjs/toolkit';
import tableNameReducer from './tableNameReducer';
import usersReducer from './usersReducer';
import countPostSlice from './countPostReducer';
import checkInputSlice from './checkInputReducer';
import switchInputSlice from './switchInputReducer';

const rootReducer = combineReducers({
    tableName: tableNameReducer,
    users: usersReducer,
    countPosts: countPostSlice,
    checkInput: checkInputSlice,
    switchInput: switchInputSlice
})

export const store = configureStore({
    reducer: rootReducer
})
```

> ```App.js```

```js
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom'
import 'bootstrap/dist/css/bootstrap.css';
import Main from './components/Main'
import Table from './components/Table';
import Nav from './components/Nav';

import { useDispatch, useSelector } from 'react-redux';
import { setTableNameAction } from './reduxToolkitSlice/tableNameReducer'
import { getUsersAction, addUserAction, deleteUserAction } from './reduxToolkitSlice/usersReducer'
import { setCountPostsActions } from './reduxToolkitSlice/countPostReducer'
import { setCheckInputAction } from './reduxToolkitSlice/checkInputReducer'
import { setSwitchInputAction } from './reduxToolkitSlice/switchInputReducer'

function App() {
  const dispatch = useDispatch();

  /* table name */
  const tableName = useSelector(state => {
    return state.tableName.tableName
  })

  const setTableName = (name) => {
    dispatch(setTableNameAction(name))
  }

  /* users */
  const users = useSelector(state => state.users.users)

  const getUsers = (e) => {
    e.preventDefault();
    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users')
        .then(res => {
          return res.json()
        })
        .then(data => dispatch(getUsersAction(data)))
    }
  }

  const addUser = (e) => {
    e.preventDefault();

    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users/1')
        .then(res => {
          return res.json()
        })
        .then(data => {
          const user = {
            ...data,
            id: Date.now()
          }
          dispatch(addUserAction(user))
        })
    }
  }

  const deleteUser = (id) => {
    dispatch(deleteUserAction(id))
  }

  /* count posts */
  const countPosts = useSelector(state => state.countPosts.countPosts);

  const setCountPosts = (value) => {
    dispatch(setCountPostsActions(value))
  }

  /* check input */
  const checkInput = useSelector(state => state.checkInput.checkInput);

  const setCheckInput = value => {
    dispatch(setCheckInputAction(value))
  }

  /* switch input */
  const switchInput = useSelector(state => state.switchInput.switchInput);

  const setSwitchInput = value => {
    dispatch(setSwitchInputAction(value))
  }

  return (
    <>
      <div className="container">
        <Router>
          <Nav />

          <div className="App">
            <Routes>
              <Route path="/" element={<Main
                tableName={tableName}
                setTableName={setTableName}
                getUsers={getUsers}
                addUser={addUser}
                countPosts={countPosts}
                setCountPosts={setCountPosts}
                checkInput={checkInput}
                setCheckInput={setCheckInput}
                switchInput={switchInput}
                setSwitchInput={setSwitchInput}
              />} />
              <Route path="/table" element={
                <Table
                  tableName={tableName}
                  users={users}
                  deleteUser={deleteUser}
                  countPosts={countPosts}
                  checkInput={checkInput}
                  switchInput={switchInput}
                />} />

            </Routes>
          </div>
        </Router>
      </div>
    </>
  );
}

export default App;
```

> ```components/Main```

```js
import { useDispatch } from 'react-redux'

const Main = ({ tableName, setTableName, getUsers, addUser, setCountPosts, countPosts, checkInput, setCheckInput, switchInput, setSwitchInput }) => {
    const dispatch = useDispatch();

    return (<>
        <form >

            <div className="mb-3">
                <label htmlFor="exampleInputEmail1" className="form-label">Название таблицы</label>
                <input onChange={e => setTableName(e.target.value)} value={tableName} type="text" className="form-control" id="exampleInputEmail1" aria-describedby="emailHelp" />
                <div id="emailHelp" className="form-text">We'll never share your email with anyone else.</div>
            </div>

            <div className="mb-3">

                <select onChange={e => setCountPosts(e.target.value)} value={countPosts} className="form-select" aria-label="Default select example">
                    <option >Выбирите кол-во записей</option>
                    <option value="10">10</option>
                    <option value="20">20</option>
                    <option value="30">30</option>
                </select>
            </div>


            <div className="mb-3 form-check">
                <input onChange={e => setCheckInput(e.target.checked)} checked={checkInput ? 'checked' : ''} type="checkbox" className="form-check-input" id="exampleCheck1" />
                <label className="form-check-label" htmlFor="exampleCheck1">Check me out</label>
            </div>

            <div className="mb-3">
                <div className="form-check form-switch">
                    <input onChange={e => setSwitchInput(e.target.checked)} checked={switchInput ? 'checked' : ''} className="form-check-input" type="checkbox" role="switch" id="flexSwitchCheckDefault" />
                    <label className="form-check-label" htmlFor="flexSwitchCheckDefault">Default switch checkbox input</label>
                </div>
            </div>

            <button onClick={e => dispatch(addUser(e))} className="btn btn-primary">Добавить 1 пользователя</button>
            <button onClick={e => dispatch(getUsers(e))} className="btn btn-primary">Добавить пользователей</button>
        </form>
    </>);
}

export default Main;
```

> ```components/Table```

```js
const Table = ({ tableName, users, deleteUser, countPosts, checkInput, switchInput }) => {
    const showUsers = () => {
        return users.map(user => {
            return (
                <tr key={user.id} onClick={() => deleteUser(user.id)}>
                    <th scope="row">1</th>
                    <td>{user.name}</td>
                    <td>{user.email}</td>
                    <td>{user.id}</td>
                </tr>
            )
        })
    }

    return (<>

        <table className="table">
            <caption>{tableName}</caption>
            <caption>{countPosts}</caption>
            <caption>{checkInput ? 'checked true' : 'checked false'}</caption>
            <caption>{switchInput ? 'switch true' : 'switch false'}</caption>
            <thead>
                <tr>
                    <th scope="col">#</th>
                    <th scope="col">First</th>
                    <th scope="col">Last</th>
                    <th scope="col">Handle</th>
                </tr>
            </thead>
            <tbody>
                {users.length > 0 ? showUsers() : 'No data'}
            </tbody>
        </table>



    </>);
}

export default Table;
```


</details>
