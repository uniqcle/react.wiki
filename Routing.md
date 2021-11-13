### Adding Routing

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
<summary>Structure</summary>

```js
// For this demo, we are using the UMD build of react-router-dom
const {
  HashRouter,
  Switch,
  Route,
  Link
} = ReactRouterDOM

const PlayerAPI = {
  players: [
    { number: 1, name: "Ben Blocker", position: "G" },
    { number: 2, name: "Dave Defender", position: "D" },
    { number: 3, name: "Sam Sweeper", position: "D" },
    { number: 4, name: "Matt Midfielder", position: "M" },
    { number: 5, name: "William Winger", position: "M" },
    { number: 6, name: "Fillipe Forward", position: "F" }
  ],
  all: function() { return this.players},
  get: function(id) {
    const isPlayer = p => p.number === id
    return this.players.find(isPlayer)
  }
}

const FullRoster = () => (
  <div>
    <ul>
      {
        PlayerAPI.all().map(p => (
          <li key={p.number}>
            <Link to={`/roster/${p.number}`}>{p.name}</Link>
          </li>
        ))
      }
    </ul>
  </div>
)

const Player = (props) => {
  const player = PlayerAPI.get(
    parseInt(props.match.params.number, 10)
  )
  if (!player) {
    return <div>Sorry, but the player was not found</div>
  }
  return (
    <div>
      <h1>{player.name} (#{player.number})</h1>
      <h2>Position: {player.position}</h2>
      <Link to='/roster'>Back</Link>
    </div>
  )
}

// The Roster component matches one of two different routes
// depending on the full pathname
const Roster = () => (
  <Switch>
    <Route exact path='/roster' component={FullRoster}/>
    <Route path='/roster/:number' component={Player}/>
  </Switch>
)

const Schedule = () => (
  <div>
    <ul>
      <li>6/5 @ Evergreens</li>
      <li>6/8 vs Kickers</li>
      <li>6/14 @ United</li>
    </ul>
  </div>
)

const Home = () => (
  <div>
    <h1>Welcome to the Tornadoes Website!</h1>
  </div>
)

// The Main component renders one of the three provided
// Routes (provided that one matches). Both the /roster
// and /schedule routes will match any pathname that starts
// with /roster or /schedule. The / route will only match
// when the pathname is exactly the string "/"
const Main = () => (
  <main>
    <Switch>
      <Route exact path='/' component={Home}/>
      <Route path='/roster' component={Roster}/>
      <Route path='/schedule' component={Schedule}/>
    </Switch>
  </main>
)

// The Header creates links that can be used to navigate
// between routes.
const Header = () => (
  <header>
    <nav>
      <ul>
        <li><Link to='/'>Home</Link></li>
        <li><Link to='/roster'>Roster</Link></li>
        <li><Link to='/schedule'>Schedule</Link></li>
      </ul>
    </nav>
  </header>
)

const App = () => (
  <div>
    <Header />
    <Main />
  </div>
)

// This demo uses a HashRouter instead of BrowserRouter
// because there is no server to match URLs
ReactDOM.render((
  <HashRouter>
    <App />
  </HashRouter>
), document.getElementById('root'))

```

</details>

### Passing Props

```js
//Passing route props history, location, match + custom props
...
<Switch>
  <Route path="/products" render={(props) => <Products  {...props} sortBy="newest" />} />
  <Route path="/posts" component={Posts} />
  <Route path="/admin" component={Dashboard} />
  <Route path="/" exact component={Home} />
</Switch>
...
```
```js
//Route params 
...
<Route path="/products/:id" component={ProductDetails} />
...
<h1>Product Details - {this.props.match.params.id} </h1>
```

```
http://localhost:3000/posts/2018/05?sortBy=newest&approved=true
npm i query-string@6.1.0
```

```js
//Optional Params
<Route path="/posts/:year?/:month?" component={Posts} />
...
import queryString from 'query-string'

const Posts = ({ match, location }) => {
  const {sortBy} = queryString.parse( location.search )
  
  return (
    <div>
      <h1>Posts</h1>
      Year: {match.params.year}, Month: {match.params.month}
      <div>{sortBy}</div>
    </div>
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