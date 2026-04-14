```npm i @reduxjs/toolkit```

> ```toolkitRedux/counterReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    counter: 100
}

export const increaseAction = createAction('INCREASE')
export const decreaseAction = createAction('DECREASE')

export default createReducer(defaultState, {
    [increaseAction]: function (state, action) {
        state.counter = state.counter + action.payload
    },
    [decreaseAction]: function (state, action) {
        state.counter = state.counter - action.payload
    }
})
```

> ```toolkitRedux/usersReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    users: [
        { name: 'John', id: 1 },
        { name: 'Bob', id: 2 },
        { name: 'Peter', id: 3 }
    ]
}

export const addUserAction = createAction('ADD_USER')
export const deleteUserAction = createAction('DELETE_USER')
export const addManyUsersAction = createAction('ADD_MANY_USERS')

export default createReducer(defaultState, {
    [addUserAction]: function (state, action) {
        state.users.push(action.payload)
    },
    [deleteUserAction]: function (state, action) {
        const index = state.users.findIndex(user => user.id === action.payload)
        state.users.splice(index, 1)
    },
    [addManyUsersAction]: function (state, action) {
        state.users = [...state.users, ...action.payload]
    }
})
```

> ```toolkitRedux/index.js```

```js
import { combineReducers, configureStore } from '@reduxjs/toolkit'
import counterReducer from './counterReducer'
import usersReducer from './usersReducer'

const rootReducer = combineReducers({
    counter: counterReducer,
    users: usersReducer
})

export const store = configureStore({
    reducer: rootReducer
})
```

<details>
<summary> Полный код </summary> 

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom/client';

import { Provider } from 'react-redux'
import { store } from './storeToolkitRedux'

import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

> ```App.js```

```js
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom'
import 'bootstrap/dist/css/bootstrap.css';

import Main from './components/Main'
import Table from './components/Table';
import Nav from './components/Nav';

import { useDispatch, useSelector } from 'react-redux'
import { setTableNameAction } from './storeToolkitRedux/tableNameReducer'
import { setCountPostAction } from './storeToolkitRedux/countPostsReducer'
import { setCheckInputAction } from './storeToolkitRedux/checkInputReducer'
import { setSwitchInputAction } from './storeToolkitRedux/switchInputReducer'
import { getUsersAction } from './storeToolkitRedux/usersReducer'

function App() {
  const dispatch = useDispatch();

  /* table name */
  const tableName = useSelector(state => state.tableName.tableName)

  const setTableName = (name) => {
    dispatch(setTableNameAction(name))
  }

  /* count posts */
  const countPosts = useSelector(state => state.countPosts.countPosts)

  const changeCountPost = (value) => {
    dispatch(setCountPostAction(value))
  }

  /* check input */
  const inputCheck = useSelector(state => state.checkInput.checkInput)

  const changeInputCheck = (payload) => {
    dispatch(setCheckInputAction(payload))
  }

  /* switch input */
  const switchInput = useSelector(state => state.switchInput.switchInput)

  const changeSwitchInput = (payload) => {
    dispatch(setSwitchInputAction(payload))
  }

  /* users */ 
  const users = useSelector(state => state.users.users)

  /* assync fetch */
  const fetchUsers = (e) => {
    e.preventDefault();
    return function (dispatch) {
      fetch('https://jsonplaceholder.typicode.com/users')
        .then(res => {
          return res.json()
        })
        .then(data => {
          console.log(data);
          dispatch(getUsersAction(data))
        }
        )
    }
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
                countPosts={countPosts}
                changeCountPost={changeCountPost}
                inputCheck={inputCheck}
                changeInputCheck={changeInputCheck}
                switchInput={switchInput}
                changeSwitchInput={changeSwitchInput}
                fetchUsers={fetchUsers}
              />} />

              <Route path="/table" element={<Table
                tableName={tableName}
                countPosts={countPosts}
                inputCheck={inputCheck}
                switchInput={switchInput}
                users={users}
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

> ```storeToolkitRedux/index.js```

```js
import { combineReducers, configureStore } from '@reduxjs/toolkit';
import tableNameReducer from './tableNameReducer';
import countPostsReducer from './countPostsReducer';
import checkInputReducer from './checkInputReducer';
import switchInputReducer from './switchInputReducer';
import usersReducer from './usersReducer';

const rootReducer = combineReducers({
    tableName: tableNameReducer,
    countPosts: countPostsReducer,
    checkInput: checkInputReducer,
    switchInput: switchInputReducer,
    users: usersReducer
})

export const store = configureStore({
    reducer: rootReducer
})
```

> ```storeToolkitRedux/tableNameReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    tableName: ''
}

export const setTableNameAction = createAction('SET_TABLE_NAME');

export default createReducer(defaultState, {
    [setTableNameAction]: function (state, action) {
        state.tableName = action.payload
    }
})
```

> ```storeToolkitRedux/countPOstsReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    countPosts: ''
}

export const setCountPostAction = createAction('ADD_COUNT_POST');

export default createReducer(defaultState, {
    [setCountPostAction]: function (state, action) {
        state.countPosts = action.payload
    }
})
```

> ```storeToolkitRedux/checkInputReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    checkInput: null
}

export const setCheckInputAction = createAction('SET_CHECK_INPUT')

export default createReducer(defaultState, {
    [setCheckInputAction]: function (state, action) {
        state.checkInput = action.payload
    }
})
```

> ```storeToolkitRedux/switchInputReducer.js```

```js
import { createReducer, createAction } from '@reduxjs/toolkit'

const defaultState = {
    switchInput: null
}

export const setSwitchInputAction = createAction('SET_SWITCH_INPUT');

export default createReducer(defaultState, {
    [setSwitchInputAction]: function (state, action) {
        state.switchInput = action.payload
    }
})
```

> ```storeToolkitRedux/usersReducer.js```

```js
import { createAction, createReducer } from '@reduxjs/toolkit';

const defaultState = {
    users: []
}

export const getUsersAction = createAction('GET_USERS');

export default createReducer(defaultState, {
    [getUsersAction]: function (state, action) {
        state.users = [...state.users, ...action.payload]
    }
})
```

> ```components/Main```

```js
import { useDispatch } from 'react-redux';

const Main = ({ tableName, setTableName, countPosts, changeCountPost, inputCheck, changeInputCheck, switchInput, changeSwitchInput, fetchUsers }) => {
    const dispatch = useDispatch();

    return (<>

        {/* При отправке ассинхр. кода */}
        <form onSubmit={e => { dispatch(fetchUsers(e)) }}>
            <div className="mb-3">
                <label htmlFor="exampleInputEmail1" className="form-label">Название таблицы</label>
                <input onChange={(e) => { setTableName(e.target.value) }} value={tableName} type="email" className="form-control" id="exampleInputEmail1" aria-describedby="emailHelp" />
                <div id="emailHelp" className="form-text">We'll never share your email with anyone else.</div>
            </div>


            <div className="mb-3">

                <select onChange={e => changeCountPost(e.target.value)} value={countPosts} className="form-select" aria-label="Default select example">
                    <option >Выбирите кол-во записей</option>
                    <option value="10">10</option>
                    <option value="20">20</option>
                    <option value="30">30</option>
                </select>
            </div>


            <div className="mb-3 form-check">
                <input onChange={e => changeInputCheck(e.target.checked)} checked={inputCheck ? 'checked' : ''} type="checkbox" className="form-check-input" id="exampleCheck1" />
                <label className="form-check-label" htmlFor="exampleCheck1">Check me out</label>
            </div>

            <div className="mb-3">
                <div className="form-check form-switch">
                    <input onChange={e => changeSwitchInput(e.target.checked)} checked={switchInput ? 'checked' : ''} className="form-check-input" type="checkbox" role="switch" id="flexSwitchCheckDefault" />
                    <label className="form-check-label" htmlFor="flexSwitchCheckDefault">Default switch checkbox input</label>
                </div>
            </div>


            <button type="submit" className="btn btn-primary">Добавить пользователей</button>
        </form>
    </>);
}

export default Main;
```

> ```components/Table```

```js
const Table = ({ tableName, countPosts, inputCheck, switchInput, users }) => {
    const showUsers = () => {
        return users.map(user => {
            return (
                <tr>
                    <th scope="row">1</th>
                    <td>{user.name}</td>
                    <td>Otto</td>
                    <td>@mdo</td>
                </tr>
            )
        })
    }

    return (<>

        <table className="table">
            <caption>{tableName}</caption>
            <caption>{countPosts}</caption>
            <caption>{inputCheck ? 'check on' : 'check off'}</caption>
            <caption>{switchInput ? 'switch on' : 'switch off'}</caption>
            <thead>
                <tr>
                    <th scope="col">#</th>
                    <th scope="col">First</th>
                    <th scope="col">Last</th>
                    <th scope="col">Handle</th>
                </tr>
            </thead>
            <tbody>
                {users.length > 0 ? showUsers() : 'Нет данных для отображения'}
            </tbody>
        </table>



    </>);
}

export default Table;
```

</details>

