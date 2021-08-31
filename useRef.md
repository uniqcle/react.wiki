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

### ```React.createRef()```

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