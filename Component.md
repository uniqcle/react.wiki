* [Functional Component](https://github.com/uniqcle/react/wiki/Component#functional-component)
* [Class Component](https://github.com/uniqcle/react/wiki/Component#class-component)
* [Life Cycle ](https://github.com/uniqcle/react/wiki/Component#life-cycle)
* [Routing](https://github.com/uniqcle/react/wiki/Component#routing)

### Functional Component

```js
import React, {useState} from 'react'

function FuncCom(){
    const [count, setCount] = useState(0);
    const [comment, setComment] = useState([])

    const myref = React.createRef();

    const btnHandler = () =>{
        let currentCount = count;
        currentCount++;
        setCount(currentCount)
    }

    const addComment = () => {
        let commentValue=myref.current.value;
        let comments = [...comment, commentValue];
        setComment(comments);
        myref.current.value=''
    }

    return(
        <>
            <h2>State Count {count}</h2>
            <button onClick={btnHandler}>Click me</button>

            <textarea ref={myref}></textarea>
            <button onClick={addComment}>Add Button</button>

            <div>
                <ul>{comment.map((item,index)=>
                    <li key={index.toString()}>{item}</li>)}
                </ul>
            </div>
        </>
    );
}

export default FuncCom;
```

<details>
<summary>Cart</summary>

```js
import React, {useState} from 'react'
import './App.css'
import Items from './Items'
import Cart from './Cart'
import items from './goods.json'


function App(){
  let [cart, setCart] = useState({}); 
  let [count, setCount] = useState(0); 

  const addToCart = (e) => {
     if( !e.target.classList.contains('add-to-cart')) return false; 
     let cartTemp = cart; 
     cartTemp[e.target.dataset.key] ? cartTemp[e.target.dataset.key]++ : cartTemp[e.target.dataset.key] = 1; 
     setCart( cartTemp ); 
     let tempCount = count; 
     tempCount++; 
     setCount( tempCount )
  }

  let showCart;
  if (count !== 0) {
      showCart =  <Cart cart={cart} goods={items}/>;
  }
  else {
      showCart = 'Empty';
  }

 return(
    <>
        <div className="container">
          <h1>Cart</h1>
          <div className="goods-field" onClick={addToCart}>
            {items.map(item=>(
              <Items title={item.title} articul={item.articul} cost={item.cost} image={item.image} key={item.articul}/>
            ))}
          </div> 
          {showCart}
        </div>

    </>
 )
}

export default App; 
```

> Items.jsx

```js
import React from 'react'

function Items(props){

    return(

        <>
        <div className="goods-block">
            <img src={props.image} alt=""/>
            <p>{props.title}</p>
            <p>{props.cost}</p>
        <button className="add-to-cart" data-key={props.articul}>Add to cart</button>
        </div>
        </>
    )
}

export default Items; 
```

> Cart.jsx

```js
import React from 'react'

function Cart(props){

    const getGoodsFromArr = (art) => {
        for (let i = 0; i < props.goods.length; i++) {
            if (art === props.goods[i]['articul']){
                return props.goods[i];
            }
        }
    }

    const renderObj = () => {
        let out = [];
        for (let key in props.cart) {
            let goods = getGoodsFromArr(key);
            out.push(
            <tr key={key}>
                <td>{goods['title']}</td>
                <td>{props.cart[key]}</td>
                <td>{props.cart[key]*goods['cost']}</td>
            </tr>);
        }
        return out;
    }

    return (
        <div className="cart-field">
            <h1>Корзина</h1>
            <table>
                <tbody>
                <tr><th>Art</th><th>Count</th><th>Cost</th></tr>        
                { renderObj() }
                </tbody>
            </table>
        </div>
        );
}

export default Cart; 
```

</details>



> Functional Component 

```js
import React, {useState, useEffect}  from 'react'; 

function Test2(props){
    const [s1, setS1] = useState(props.arg); 

    const  buttonHandler = () => {
        console.log('button handler')
        let val = s1; 
        val++; 
        setS1(val)
    }

    //Выполняется после прорисовки компонента каждый раз
    useEffect(()=>{
        console.log('effect')
    }); 


    console.log( 'render before return')
    return(
        <>
        <div>
            {console.log('render in return')}
        </div>
        
        <button onClick={buttonHandler}>Push</button>
        { <div>{s1}</div>  }
        </>
    )
}

export default Test2; 
```

### Routing

```
npm install react-router
npm install react-router-dom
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