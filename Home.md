Welcome to the react wiki!


```js
// Prepare folder
npx create-react-app my-app
cd my-app
npm start
```

<details>
<summary>Template React App</summary>

```./public/index.html```
```html
...
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
   </body>
...
```

```./src/index.js```
```js
import React from 'react';
import {render} from 'react-dom'; 
import App from './components/App'

render( <App/>, document.getElementById('root')); 
```

```./src/App.js```

```js
import React from 'react'; 
import Article from './components/Article'

function App() {

  return (
    <div className="App">
      <Article />
    </div>
  );
}

export default App;
```

```./src/components/Article```

```js
function Article(){
    return(
        <div>
            <h2>Title Article</h2>
            <section>Section body...</section>
        </div>
    ); 
}

export default Article; 
```

</details>