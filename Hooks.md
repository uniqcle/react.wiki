* [```useState```](https://github.com/uniqcle/react/wiki/Hooks#usestate)
* [```useEffect```](https://github.com/uniqcle/react/wiki/Hooks#useeffect)
* [Custom Hooks](https://github.com/uniqcle/react/wiki/Hooks#custom-hooks)
* [Fetching Data with Hooks](https://github.com/uniqcle/react/wiki/Hooks#fetching-data-with-hooks)
* [```useRef```](https://github.com/uniqcle/react/wiki/Hooks#useref)

### ```useState```

```js
import React, { useState } from 'react';

function Counter(props) {

    // const array = useState(0)
    // const count = array[0];
    // const setState = array[1]

    const [count, setCount] = useState(0)
    const [name, setName] = useState('')

    return (
        <div>
            <input type="text" onChange={e => setName(e.target.value)} />
            {name} clicked {count} times
            <button onClick={() => setCount(count + 1)}>Increase</button>
        </div>
    );
}

export default Counter;
```

### ```useEffect```

> ```useEffect(callback[, dependencies]);```

```useEffect``` позволяет управлять различными сопутствующими действиями в функциональном компоненте или то, что называется "side effects" (побочные эффекты), например, извлечение данных, ручное изменение структуры DOM, использование таймеров, логгирование и т.д.. То есть в ```useEffect``` выполняет те действия, которые мы не можем выполнить в основной части функционального компонента. Этот хук фактически служит той же цели, что методы жизненного цикла ```componentDidMount```, ```componentDidUpdate``` и ```componentWillUnmount``` в классах-компонентах.

> every rendering.

```js
import { useEffect } from 'react';
function MyComponent() {
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`
    });
    //componentDidMount
    //componentDidUpdate  
}
```

> Once after the initial rendering. ```componentDidMount()```

```js
import { useEffect } from 'react';
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`
    }, []);
    //componentDidMount
}
```

> any depenendecy value changes. ```componentDidUpdate```

```js
import { useEffect, useState } from 'react';
function MyComponent({ prop }) {
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`
    }, [count]);
    //componentDidUpdate
}
```

> ```componentWillUnmount```

```js
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`

        return () => {
            // do something...
            console.log('bye bye ')
        }
    }, []);
    //componentWillUnmount
```

### ```Custom Hooks```

> ```Counter.jsx```

```js
import React, { useState } from 'react';
import useDocumentTitle from './useDocumentTitle'

function Counter(props) {

    // const array = useState(0)
    // const count = array[0];
    // const setState = array[1]

    const [count, setCount] = useState(0)
    const [name, setName] = useState('')

    useDocumentTitle(`${name} is clicking ${count} times`);

    return (
        <div>
            <input type="text" onChange={e => setName(e.target.value)} />
            {name} clicked {count} times
            <button onClick={() => setCount(count + 1)}>Increase</button>
        </div>
    );
}

export default Counter;
```

> ```useDocumentTitle.js```

```js
import { useEffect } from 'react'

export default function useDocumentTitle(title) {

    useEffect(() => {
        document.title = title

        //for componentWillUnmount
        return () => {
            // do something...
            console.log('bye bye ')
        }
    });
}
```

### Fetching Data with Hooks

```js
import React, { useEffect, useState } from 'react';
import axios from 'axios'

function Users(props) {
    const [users, setUsers] = useState([])

    useEffect(() => {

        async function getUsers() {
            const result = await axios('https://jsonplaceholder.typicode.com/users')
            setUsers(result.data);
        }
        getUsers();
    })

    return (
        <div>
            <ul>
                {users.map(user => (
                    <li key={user.id}>{user.name}</li>
                )
                )}
            </ul>
        </div>
    );
}

export default Users;
```
### ```useRef()```

```App.js```
```js
import React, {useState, useRef } from 'react'; 
...
function App() {
 
  const [title, setTitle] = useState(''); 

  const addNewPost=(e)=>{
     e.preventDefault()
     console.log( title )
     console.log(bodyInputRef.current.value)
  }

  const bodyInputRef = useRef(); 
...
<MyInput
          placeholder = "Описание..."
          ref={bodyInputRef} 
        />
        <MyButton 
          onClick={addNewPost}>
          create post
        </MyButton>
...
```
```MyInput.jsx```
```js
import React from 'react'
import classes from './MyInput.module.css'


const MyInput = React.forwardRef((props, ref)=>{
    return (
        <input ref={ref} {...props} className={classes.my_input}/>
    ); 
})

export default MyInput; 
```

> ```React.createRef()```

```js
import React from 'react'

function App() {
  let textInput = React.createRef(); 

  const showInput = (e) =>{
    //console.log(e.target)
    console.log(textInput.current)
  }

  return (
    <div className="App">

        <section>
          <input 
          type="text" 
          onChange={showInput}
          ref={textInput}
          />
        </section>
    </div>
  );
}

export default App;
```