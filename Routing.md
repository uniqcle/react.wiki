### Routing

```
plugin Auto Import - ES6, TS, JSX, TSX
react-router-dom@4.3.1
```

> ```index.js```

```js
...
import {BrowserRouter} from 'react-router-dom'
...
  <BrowserRouter>
      <App />
  </BrowserRouter>
...
```
> ```App.js```
```js
import {Route, Switch} from 'react-router-dom; 
... 
return (
  <div>
    <NavBar />
    <div className="content">
      <Route path="/products" component={Products} />
      <Route path="/posts" component={Posts} />
      <Route path="/admin" component={Dashboard} />
      <Route path="/" exact component={Home} />   //use exact
    </div>
  </div>
);
...
```
```js
...
<div className="content">
  <Switch >                                      // use switch
  <Route path="/products" component={Products} />
  <Route path="/posts" component={Posts} />
  <Route path="/admin" component={Dashboard} />
  <Route path="/"  component={Home} />
  </Switch>
</div>
```

```navbar.js```
```js
import {Link} from 'react-router-dom'
...
<ul>
  <li>
   <Link to="/">Home</Link>
  </li>
...
```

<details>
<summary>MPA</summary>

```App.js```
```js
import Header from './Header'
import Home from './Home'
import About from './About'
import Category from './Category'
import CategoryDescription from './CategoryDescription'
import Error from './Error'
import {BrowserRouter as Router, Switch, Route, Link} from 'react-router-dom'

function App() {
  return (
      <>
        <Header />

        <Router>
          <Switch>
            <Route exact path="/" component={Home}/>
            <Route path="/about" component={About}/>
            <Route exact path="/cat" component={Category}/>
            <Route path="/cat/:categoryName" component={CategoryDescription}/>
            <Route component={Error}/>
          </Switch>
        </Router>
      </>
  );
}

export default App;
```

```Header.jsx```
```js

function Header() {
  return (
      <>
      <nav>
       <ul>
          <li><a href="/">Главная</a></li>
          <li><a href="/about">О сайте</a></li>
          <li><a href="/cat">Категории</a></li>
        </ul>
        </nav>
      </>
  );
}

export default Header;
```

```Category.jsx```
```js
import {useRouteMatch} from 'react-router-dom'

function Category() {
  let match = useRouteMatch(); 

    return (
        <>
          <h1>Category...</h1>
          
          <ul>
            <li><a href={`${match.url}/notebooks`}>Ноутбуки</a></li>
            <li><a href={`${match.url}/monitor`}>Мониторы</a></li>
            <li><a href={`${match.url}/cellphone`}>Мобильные телефоны</a></li>
          </ul>

        </>
    );
  }
  
  export default Category;
```
```CategoryDescription.jsx```
```js
import {useParams} from 'react-router-dom'

function CategoryDescription(){
    let {categoryName} = useParams()

    return(
        <>
            <a href="/cat">Назад</a>
            <h2>Категория: {categoryName}</h2>
        </>
    )
}

export default CategoryDescription; 
```

</details>

<details>
<summary>SPA</summary>

```App.jsx```
```js
import {BrowserRouter as Router, Switch, Route, Link} from 'react-router-dom'
import Home from './Home'
import About from './About'
import Category from './Category'
import CategoryDescription from './CategoryDescription'
import Error from './Error'

function App() {
  return(
    <>
      <Router>

      <nav>
       <ul>
          <li><Link to="/">Главная</Link></li>
          <li><Link to="/about">О сайте</Link></li>
          <li><Link to="/cat">Категории</Link></li>
        </ul>
        </nav>

        <Switch>
          <Route exact path="/" component={Home}/>
          <Route path="/about" component={About}/>
          <Route exact path="/cat" component={Category}/>
          <Route path="/cat/:categoryName" component={CategoryDescription}/>
          <Route component={Error}/>
        </Switch>
      </Router>
    </>
  ) 

}

export default App;
```

```Category.jsx```
```js
import {useRouteMatch} from 'react-router-dom'
import {Link} from 'react-router-dom'

function Category() {
  let match = useRouteMatch(); 

    return (
        <>
          <h1>Category...</h1>
          
          <ul>
            <li><Link to={`${match.url}/notebooks`}>Ноутбуки</Link></li>
            <li><Link to={`${match.url}/monitor`}>Мониторы</Link></li>
            <li><Link to={`${match.url}/cellphone`}>Мобильные телефоны</Link></li>
          </ul>

        </>
    );
  }
  
  export default Category;
```

```CategoryDescription.jsx```

```js
import {useParams} from 'react-router-dom'
import {Link} from 'react-router-dom'

function CategoryDescription(){
    let {categoryName} = useParams()

    return(
        <>
            <Link to="/cat">Назад</Link>
            <h2>Категория: {categoryName}</h2>
        </>
    )
}

export default CategoryDescription; 
```


</details>