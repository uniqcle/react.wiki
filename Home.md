Welcome to the react wiki!


```js
// Prepare folder
npx create-react-app my-app
cd my-app
npm start
```

```js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
 

ReactDOM.render(

  <App />, 
 
  
  // React.createElement('button', {
  //   disabled: false, 
  //   onClick: ()=> console.log( 'console...')
  // }, 'Click me...'), 
   
  document.getElementById('root')
);
```


```js
import React, {useState} from 'react'; 

function App() {

  const [likes, setLikes] = useState(5); 
  const [value, setValue] = useState('Текст в инпуте')

  function increm(){
    setLikes( likes + 1); 
  }

  function decrem(){
    setLikes( likes - 1 ); 
  }

  

  return (
    <div className="App">
      <h1>{likes}</h1>
      <h2>{value}</h2>
      <input 
      type = "text" 
      value={value}
      onChange={event=>setValue(event.target.value)}
      
      />
      <button onClick = {increm}>Increment</button>
      <button onCLick = {decrem}>Decrement</button>
    </div>
  );
}

export default App;
```