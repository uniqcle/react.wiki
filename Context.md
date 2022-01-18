* [Context in Class Component](https://github.com/uniqcle/react/wiki/Context#context-in-class-component)
* [Context in Functional Components](https://github.com/uniqcle/react/wiki/Context#context-in-functional-components)
* [Updating the Context](https://github.com/uniqcle/react/wiki/Context#updating-the-context)
* [Consuming Multiple Contexts](https://github.com/uniqcle/react/wiki/Context#consuming-multiple-contexts)

### Context in Class Component

> ```userContext.js```

```js
import React from 'react'

const UserContext = React.createContext();
UserContext.displayName = "UserContext";

export default UserContext; 
```

> ```app.js```

```js
import React, { Component } from 'react';
import MoviePage from './context/MoviePage'
import UserContext from './context/userContext';

class App extends Component {
  state = {
    currentUser: { name: "Uniqcle" }
  }

  render() {
    return (
      <UserContext.Provider value={this.state.currentUser}>
        <div>
          <MoviePage />
        </div>
      </UserContext.Provider>
    );
  }
}

export default App;
```

> ```MoviePage.jsx``` Skip this component

```js
import React, { Component } from 'react';
import MovieList from './MovieList';

class MoviePage extends Component {
    render() {
        return (
            <div>
                <MovieList />
            </div>
        );
    }
}

export default MoviePage;
```

> ```MovieList.jsx```

```js
import React, { Component } from 'react';
import UserContext from './userContext'
import MovieRow from './MovieRow'

class MovieList extends Component {
    //1 way. 
    static contextType = UserContext;

    componentDidMount() {
        let value = this.context
        console.log(value)
    }

    render() {
        return (
            //use in render
            <UserContext.Consumer>
                {userContext => <div> Movie List {userContext.name} <MovieRow /> </div>}
            </UserContext.Consumer>
        );
    }
}

//2 way. use in methods like componentDidMount
//MovieList.contextType = UserContext;

export default MovieList;
```

### Context in Functional Components

> ```MovieRow.jsx```

```js
import React, { useContext } from 'react';
import UserContext from './userContext';

function MovieRow(props) {
    const currentUser = useContext(UserContext)

    return (
        <div>
            {currentUser.name}
        </div>
    );
}

export default MovieRow;
```

### Updating the Context

> ```app.js```

```js
  handleLoggedIn = (username) => {
    console.log("Getting the user: " + username)
    const user = { name: "Uniqcle" }
    this.setState({ currentUser: user })
  }

  state = {
    currentUser: { name: null }
  }

  render() {
    return (
      <UserContext.Provider value={
        //send object
        { currentUser: this.state.currentUser, onLoggedIn: this.handleLoggedIn }
      }>
        <div>
          <MoviePage />
          <Login />
        </div>
      </UserContext.Provider>
...
```
> ```MovieList.jsx```
```js
...
<UserContext.Consumer>
    {userContext => (
        <div>
            Movie List {userContext.currentUser ? userContext.currentUser.name : ""}
            <MovieRow />
        </div>)}
</UserContext.Consumer>
...
```
> ```MovieRow.jsx```
```js
    return (
        <div>
            Movie Row {userContext ? userContext.currentUser.name : ""}
        </div>
```
> ```Login.jsx```
```js
import React, { useContext } from 'react';
import UserContext from './userContext'

function Login(props) {
    const userContext = useContext(UserContext)

    return (
        <div>
            <button onClick={() => userContext.onLoggedIn('username')}>Login</button>
        </div>
    );
}
```
### Consuming Multiple Contexts

> ```cartContext.js```
```js
import React, { createContext } from 'react'

const CartContext = React.createContext();
CartContext.displayName = 'CartContext'

export default CartContext; 
```

> ```app.jsx```

```js
...
import UserContext from './context/userContext';
import CartContext from './context/cartContex'
...
  render() {
    return (
      <CartContext.Provider value={{ cart: [] }}>
        <UserContext.Provider value={
          //send object
          { currentUser: this.state.currentUser, onLoggedIn: this.handleLoggedIn }
        }>
          <div>
            <MoviePage />
            <Login />
          </div>
        </UserContext.Provider>
      </CartContext.Provider>
...
```

> ```MovieRow.jsx```

```js
import CartContext from './cartContex'

function MovieRow(props) {
    const userContext = useContext(UserContext)
    const cartContext = useContext(CartContext)
 
    return (
        <div>
            Movie Row {userContext ? userContext.currentUser.name : ""}
...
```