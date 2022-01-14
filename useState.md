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