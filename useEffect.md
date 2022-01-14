> ```useEffect(callback[, dependencies]);```

```useEffect``` позволяет управлять различными сопутствующими действиями в функциональном компоненте или то, что называется "side effects" (побочные эффекты), например, извлечение данных, ручное изменение структуры DOM, использование таймеров, логгирование и т.д.. То есть в ```useEffect``` выполняет те действия, которые мы не можем выполнить в основной части функционального компонента. Этот хук фактически служит той же цели, что методы жизненного цикла ```componentDidMount```, ```componentDidUpdate``` и ```componentWillUnmount``` в классах-компонентах.

### Not provided

every rendering.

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

Once after the initial rendering. ```componentDidMount()```

```js
import { useEffect } from 'react';
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`
    }, []);
    //componentDidMount
}
```

### Has props or state values [prop1, prop2, ..., state1, state2]

When any depenendecy value changes. ```componentDidUpdate```

```js
import { useEffect, useState } from 'react';
function MyComponent({ prop }) {
    useEffect(() => {
        document.title = `${name} has clicked ${count} times!`
    }, [count]);
    //componentDidUpdate
}
```

```componentWillUnmount```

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