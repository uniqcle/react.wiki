- [Functional Component Template]()
- [Stateless Functional Component]()
- [Destructuring Arguments](https://github.com/uniqcle/react/wiki/Functional-Component#destructuring-arguments)


### Functional Component Template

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


### Stateless Functional Component

```js
//Stateless Function Component. sfc->
const Navbar = (props) => {
    return (
        <>

            <nav className="navbar navbar-light bg-light">
                <div className="container-fluid">
                    <a className="navbar-brand" href="#">Navbar</a>

                    <h3>Example heading <span class="badge badge-secondary">{props.totalCheckers}</span></h3>
                </div>
            </nav>
        </>
    );
}

export default Navbar;
```

### Destructuring Arguments

```js
//parent
...
<Navbar totalCheckers={this.state.counters.filter(c => c.value > 0).length} />
<main className="container">
...
//children
...
const Navbar = ({ totalCheckers }) => {
    return (
        <>
...
```

<details>
<summary>Destructing Arguments</summary>

```js
import React, { Component } from 'react';
import Checker from './checker'

class Checkers extends Component {

    render() {
        const { checkers, onIncrement, onDelete, onReset, checker } = this.props

        if (checkers.length === 0) return <p>There are no checkers</p>

        return (
            <>

                <table className="table table-hover table-sm">
                    <thead>
                        <tr>
                            <th scope="col">#</th>
                            <th scope="col">Title</th>
                            <th scope="col">Value</th>
                            <th scope="col"></th>
                            <th scope="col"></th>
                        </tr>
                    </thead>
                    <tbody>
                        {this.props.checkers.map(checker => (
                            <Checker
                                key={checker.id}
                                onIncrement={onIncrement}
                                onDelete={onDelete}
                                onReset={onReset}
                                checker={checker}
                            />
                        ))}


                    </tbody>
                </table>

                <button
                    onClick={() => onReset()}
                    className="btn btn-dark btn-sm">Reset</button>

            </>
        );
    }
}

export default Checkers;
```

</details>