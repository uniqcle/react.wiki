> ```useEffect(callback[, dependencies]);```

* ```callback``` is the function containing the side-effect logic. callback is executed right after changes were being pushed to DOM.
* ```dependencies``` is an optional array of dependencies. ```useEffect()``` executes callback only if the dependencies have changed between renderings.

Хук ```useEffect``` позволяет управлять различными сопутствующими действиями в функциональном компоненте или то, что называется "side effects" (побочные эффекты), например, извлечение данных, ручное изменение структуры DOM, использование таймеров, логгирование и т.д.. То есть в ```useEffect``` выполняет те действия, которые мы не можем выполнить в основной части функционального компонента. Этот хук фактически служит той же цели, что методы жизненного цикла ```componentDidMount```, ```componentDidUpdate``` и ```componentWillUnmount``` в классах-компонентах.

### Not provided

the side-effect runs after every rendering.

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

### An empty array ```[]```

the side-effect runs once after the initial rendering. Analog ```componentDidMount()```

```js
import { useEffect } from 'react';
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`
    }, []);
    //componentDidMount
}
```

### Has props or state values [prop1, prop2, ..., state1, state2]

the side-effect runs only when any depenendecy value changes. Analog ```componentDidUpdate```

```js
import { useEffect, useState } from 'react';
function MyComponent({ prop }) {
  const [state, setState] = useState('');
  useEffect(() => {
    // Runs ONCE after initial rendering
    // and after every rendering ONLY IF `prop` or `state` changes
  }, [prop, state]);
}
```


<details>
<summary>Разница на классах и в функциональном стиле</summary>

```js
import React, {Component} from 'react'

export default class DataLoader extends Component{
    constructor(){
        super(); 
        this.state = {
            data : []
        }

    }

    componentDidMount(){

        fetch('https://jsonplaceholder.typicode.com/users')
            .then( response => response.json() )
            .then( data => {
                console.log( data )
                this.setState( {data} )
            });
    }

    render(){
        return(
            <div>
                <ul>
                    {this.state.data.map(item=>(
                       <li key={item.id.toString()}>{item.name}</li> 
                    ))}
                </ul>
            </div>
        );
    }
}
```

```js
import React, {useState, useEffect} from 'react'

export default function DataLoaderHook(){
    const [data, setData] = useState([])

    //принимает ф-ю, кот. будет обрабатывать этот useEffect
    //Используется для перехвата многих состояний жизненного цикла компонента
    useEffect(()=>{ 
        
        fetch('https://jsonplaceholder.typicode.com/users')
        .then( response => response.json() )
        .then( data => {
            console.log( data )
            setData( data )
        });

    }, [])

    return(
        <div>
            <ul>
                {data.map(item=>(
                    <li key={item.id}>{item.name}</li>
                ))}
            </ul>
        </div>
    )
}
```

</details>