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