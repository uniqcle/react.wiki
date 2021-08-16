```js
import React, {useState} from 'react'; 

function App() {

  const [likes, setLike ] = useState(1); 

  function increm(){
    setLike( likes + 1)
  }

  function decrem(){
    setLike( likes - 1)
  }

  return (
    <div className="App">
      <Article />

      <h3>{likes}</h3>

      <button onClick = {increm}>Increment</button>
      <button onClick = {decrem}>Decrement</button>
    </div>
  );
}

export default App;
```