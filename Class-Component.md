- [Class Component Template](https://github.com/uniqcle/react/wiki/Class-Component#class-component-template)
- [Binding Event Handlers](https://github.com/uniqcle/react/wiki/Class-Component#binding-event-handlers)
- [Passing Event Arguments](https://github.com/uniqcle/react/wiki/Class-Component#passing-event-arguments)
- [Passing Data to Components](https://github.com/uniqcle/react/wiki/Class-Component#passing-data-to-components)
- [Passing Children](https://github.com/uniqcle/react/wiki/Class-Component#passing-children)
- [Raising and Handling Events](https://github.com/uniqcle/react/wiki/Class-Component#raising-and-handling-events)
- [Removing the Local State](https://github.com/uniqcle/react/wiki/Class-Component#removing-the-local-state)
- [Lifting the State Up](https://github.com/uniqcle/react/wiki/Class-Component#lifting-the-state-up)


### Class Component Template

```js
import React, { Component } from 'react';

class Counter extends React.Component {
    state = {
        count: 0,
        tags: ['tag1', 'tag2', 'tag3']
    }

    styles = {
        fontSize: 50,
        fontWeight: 'bold'
    }

    // constructor() {
    //     super();
    //     this.handleIncrement = this.handleIncrement.bind(this)
    // }

    formatCount() {
        const { count } = this.state;
        return count === 0 ? 'Zero' : count;
    }

    renderTags() {
        const { tags } = this.state;

        if (tags.length === 0) return 'There are no tags'

        return (
            <ul>
                {this.state.tags.map(tag => <li key={tag} >{tag}</li>)}
            </ul>
        )
    }

    handleIncrement = (product) => {
        console.log(this)
        console.log(product)
        this.setState({ count: this.state.count + 1 })
    }

    doHandleIncrement = () => {
        this.handleIncrement({ product: 1 })
    }

    render() {

        return (
            <React.Fragment>

                <span style={this.styles} className={this.getBadgeClasses()}>{this.formatCount()}</span>

                <button
                    onClick={() => this.handleIncrement({ product: 1 })}
                    className="btn btn-secondary btn-sm">
                    Increment
                </button>

                {this.state.tags.length === 0 && "Please, create a tags"}
                {this.renderTags()}

            </React.Fragment>);
    }

    getBadgeClasses() {
        let classes = "badge m-2 badge-";
        classes += (this.state.count === 0) ? "warning" : "primary";
        return classes;
    }
}

export default Counter;
```

<details>
<summary>Cart</summary> 

> App.js

```js
import React from 'react'
import './App.css'
import goodsArr from './goods.json'
import Goods from './Goods.jsx'
import Cart from './Cart'

class App extends React.Component {
  constructor(){
    super();
    this.state = {
      cart: {}, 
      count: 0
    }
  }


  addToCart = (e) => {
    if(!e.target.classList.contains('add-to-cart')) return false; 
    console.log( e.target )
    let cartTemp = this.state.cart; 
    cartTemp[e.target.dataset.key] ? cartTemp[e.target.dataset.key]++ :  cartTemp[e.target.dataset.key] = 1; 
    this.setState({cart: cartTemp}) 
    let count = this.state.count; 
    count++; 
    this.setState({'count': count})

  }
 

  render() {

    let showCart
  
    if(this.state.count !== 0){
      showCart = <Cart cart={this.state.cart} goods={goodsArr}/>
    } else {
      showCart = 'Empty'
    }

    return(
      <>
          <div className="container">
            <h1>Cart</h1>
              <div className="goods-field" onClick={this.addToCart}>
            
              {goodsArr.map(item=> (
                <Goods title={item.title} cost={item.cost} image={item.image} articul={item.articul} key={item.articul} />
              ))}
              </div>
              
              {showCart} 
          </div>

             
      </>
       
    )
  }
 
}

export default App;
```

> Goods.js

```js
import React from 'react'

class Goods extends React.Component {

    render() {
        return (
            <>
                <div className="goods-block">
                    <img src={this.props.image} alt=""/>
                    <p>{this.props.title}</p>
                    <p>{this.props.cost}</p>
                    <button className="add-to-cart" data-key={this.props.articul}>Add to cart</button>
                </div>
            </>
        )
    }
}

export default Goods;
```

> cart.js

```js
import React from 'react'

class Cart extends React.Component {

getGoodFromArr = (art) => {
    for (let i = 0; i < this.props.goods.length; i++) {
        if (art === this.props.goods[i]['articul']){
            return this.props.goods[i];
        }
    }
}    


renderObj = () => {
    let out = []; 
    for(let key in this.props.cart ){
        let good = this.getGoodFromArr(key); 
        console.log( good ); 
        out.push(
            <tr key={key}>
                <td>{good['title']}</td>
                <td>{this.props.cart[key]}</td>
                <td>{this.props.cart[key]*good['cost']}</td>
            </tr>);

    }
    return out; 
}    

render(){
    return (
        <div className="cart-field">
            <h1>Корзина</h1>
            <table>
                <tbody>
                <tr><th>Art</th><th>Count</th><th>Cost</th></tr>        
                {  this.renderObj()  }
                </tbody>
            </table>
        </div>
        );
}
}

export default Cart;
```

</details>

<details>
<summary>Movies Component</summary>

```js
import React, {Component} from 'react'
import { getMovies } from '../services/fakeMovieService'

class Movies extends Component{

    state = {
      movies: getMovies()
    }

    handleDelete = movie => {
      
      const { _id: movieId } = movie; 

      let movies = this.state.movies.filter( movieItem => {
        return movieItem._id !== movieId; 
      })


      this.setState({ movies })
    }

    render(){

        const { length: count } = this.state.movies; 

        if( count === 0 ) return <p>There are no movies</p>

        return (
         <>

          <span>There are {this.state.movies.length} items</span>  
          <table className="table">
              <thead > 
                <tr>
                  <th scope="col">Title</th>
                  <th scope="col">Genre</th>
                  <th scope="col">Stock</th>
                  <th scope="col">Rate</th>
                  <th></th>
                </tr>
              </thead>
              <tbody>

                  {this.state.movies.map( movie => (
                    <tr key={movie._id}> 
                      <td>{movie.title}</td>
                      <td>{movie.genre.name}</td>
                      <td>{movie.numberInStock}</td>
                      <td>{movie.dailyRentalRate}</td>
                      <td>
                        <button 
                          onClick={ ()=> this.handleDelete( movie ) }
                          type="button" 
                          className="btn btn-danger btn-sm"
                        >
                          Danger
                        </button>
                      </td>
                    </tr>
                  ))}
               
      
              </tbody>
          </table>
          
          </>

        )
    }
}

export default Movies;
```

</details>

### Binding Event Handlers

> Binding in ```constructor()```

```js
...
    constructor() {
        super();
        this.handleButton = this.handleButton.bind(this)
    }


    render() {
        return (
            <>
             <button onClick={this.handleButton}>Click</button>
            </>
        )
    }


    handleButton() {
        console.log('increment', this) 
    }
```

> Arrow Function

```js
    render() {
        return (
            <>
                <button onClick={this.handleButton}>Click</button>
            </>
        )
    }


    handleButton = () => {
        console.log('increment', this)
    }
```

### Passing Event Arguments

> Wrap Function

```js
    handleIncrement = (product) => {
        console.log( product )
        //console.log('this is ', this)
        this.setState({count: this.state.count + 1})
    }

    doHandleIncrement = () => {
        this.handleIncrement({id:1})
    }

    
    render(){
        return(
            <>
                <button 
                onClick={this.doHandleIncrement} //function reference call
                className="btn btn-primary"
                >Click
                </button>
```

> inline function reference call

```js
    handleIncrement = (product) => {
        console.log( product )
        //console.log('this is ', this)
        this.setState({count: this.state.count + 1})
    }

    render(){
        return(
            <>
                <button 
                onClick={ () => {this.handleIncrement( {id:1} )} } //inline function reference call
                className="btn btn-primary"
                >Click
                </button>
            </>
        )
    }
```

### Passing Data to Components

> setting

```js
import React, {Component} from 'react'
import Count from './count'

export default class Counts extends Component{

    state = {
        counts: [
            {id: 1, value: 4}, 
            {id: 2, value: 0}, 
            {id: 3, value: 3}, 
            {id: 4, value: 0}, 
        ]
    }

    render(){
        return(
            <>
            {this.state.counts.map( item => (
                <Count key={item.id} value={item.value} selected={true}/>
                <Count key={item.id} value={item.value} selected}/>
            ) )}
            </>
        )
    }
}
```

> getting

```js
 
class Count extends Component{
    state = {
        count: this.props.value,
```

### Passing Children

```js
            {this.state.counts.map( item => (
                <Count key={item.id} value={item.value} selected={true}>
                    <h2>Title  element {item.id}</h2>
                </Count>
            ) )}
```

>children

```js
return(
            <>
            {this.props.children}
...
```

### Raising and Handling Events

> without parameters.  

```js
//counts.jsx
export default class Counts extends Component{

    state = {
        counts: [
            {id: 1, value: 4}, 
            {id: 2, value: 0}, 
            {id: 3, value: 3}, 
            {id: 4, value: 0}, 
        ]
    }

    handleDelete = () => {
        console.log( 'handleDelete called')
    }

    render(){
        return(
            <>
            {this.state.counts.map( item => (
                <Count 

                onDelete={this.handleDelete}

                key={item.id} 
                value={item.value} 
                selected={true}>
...
```

> ```count.jsx```

```js
...
            <button
            onClick={this.props.onDelete}
            className="btn btn-danger sm-2 m-2">Delete
            </button>
...
```

> with parameters.

```js
import React, { Component } from 'react';
import Counter from './counter'

class Counters extends Component {
    state = {
        counters: [
            { id: 1, value: 4 },
            { id: 2, value: 2 },
            { id: 3, value: 43 },
            { id: 4, value: 7 },
        ]
    }

    handleDelete = (counter) => {
        console.log('handleDelete', counter)
        const filtered = this.state.counters.filter(item => {
            return item.id !== counter.id
        })

        this.setState({ counters: filtered })
    }

    render() {
        return (
            <>
                {this.state.counters.map(counter => (
                    <Counter
                        key={counter.id}
                        onDelete={this.handleDelete}
                        counter={counter}
                    />
                ))}
            </>
        );
    }
}

export default Counters;
```

> ```counter.jsx```

```js
...
<button
    onClick={ () => this.props.onDelete(this.props.counter) }
    className="btn btn-danger sm-2 m-2">
    Delete
</button>
...
```


### Removing the Local State

```js
import React, { Component } from 'react';
import Counter from './counter'

class Counters extends Component {
    state = {
        counters: [
            { id: 1, value: 4 },
            { id: 2, value: 2 },
            { id: 3, value: 43 },
            { id: 4, value: 0 },
        ]
    }

    handleIncrement = (counter) => {
        const counters = [...this.state.counters];
        const index = counters.indexOf(counter)
        counters[index] = { ...counter }
        counters[index].value++;
        this.setState({ counters })
    }

    handleDelete = (counter) => {
        const filtered = this.state.counters.filter(item => {
            return item.id !== counter.id
        })
        this.setState({ counters: filtered })
    }

    handleReset = () => {
        const counters = this.state.counters.map(c => {
            c.value = 0;
            return c;
        })
        this.setState({ counters })
    }

    render() {
        return (
            <>
                <button
                    onClick={this.handleReset}
                    className="btn-primary btn-sm m-2">Reset</button>

                {this.state.counters.map(counter => (
                    <Counter
                        key={counter.id}
                        onIncrement={this.handleIncrement}
                        onDelete={this.handleDelete}
                        counter={counter}
                    />
                ))}
            </>
        );
    }
}

export default Counters;
```

> ```counters.jsx```

```js
//state со счетчиком убираем
state = {
    //value: this.props.counter.value,
    imgUrl: "https://cdn.pixabay.com/photo/2015/03/26/09/47/sky-690293_960_720.jpg",
    imgRandomUrl: "https://picsum.photos/200",
    tags: ['tag1', 'tag2', 'tag3']
}
...
<button
    onClick={() => this.props.onIncrement(this.props.counter)}
    className="btn btn-primary">
    Click
</button>
...
```

### Lifting the State Up


```js
//app.jsx
class App extends Component {

  state = {
    counters: [
      { id: 1, value: 4 },
      { id: 2, value: 2 },
      { id: 3, value: 43 },
      { id: 4, value: 0 },
    ]
  }
  handleIncrement = (counter) => {
    ... 
    this.setState({ counters })
  }
...
<main className="container">
  <Counters
    counters={this.state.counters}
    onReset={this.handleReset}
    onIncrement={this.handleIncrement}
    onDelete={this.handleDelete}
  />
</main>
...
//counters.jsx
...
{this.props.counters.map(counter => (
    <Counter
        key={counter.id}
        onIncrement={this.props.onIncrement}
        onDelete={this.props.onDelete}
        counter={counter}
    />
))}
...

// counter.jsx
...
<span className={this.setClassBadge()} style={this.styles.stylesBtn}>{this.formatCount()}</span>

<button
    onClick={() => this.props.onIncrement(this.props.counter)}
    className="btn btn-primary">
    Click
</button>

<button
    onClick={() => this.props.onDelete(this.props.counter)}
    className="btn btn-danger sm-2 m-2">
    Delete
</button>

{this.state.tags.length === 0 && "Please, create a new tag!"}
...
```

<details>
<summary>Lifting the State up</summary>

> ```index.js```

```js
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import reportWebVitals from './reportWebVitals';
import 'bootstrap/dist/css/bootstrap.css';
import App from './App'

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```

> ```App.js```

```js
import React, { Component } from 'react';
import './App.css';
import Counters from './components/counters'
import Navbar from './components/navbar'

class App extends Component {

  state = {
    counters: [
      { id: 1, value: 4 },
      { id: 2, value: 2 },
      { id: 3, value: 43 },
      { id: 4, value: 0 },
    ]
  }

  handleIncrement = (counter) => {
    const counters = [...this.state.counters];
    const index = counters.indexOf(counter)
    counters[index] = { ...counter }
    counters[index].value++;
    this.setState({ counters })
  }

  handleDelete = (counter) => {
    const filtered = this.state.counters.filter(item => {
      return item.id !== counter.id
    })
    this.setState({ counters: filtered })
  }

  handleReset = () => {
    const counters = this.state.counters.map(c => {
      c.value = 0;
      return c;
    })
    this.setState({ counters })
  }

  render() {
    return (
      <>
        <Navbar />
        <main className="container">
          <Counters
            counters={this.state.counters}
            onReset={this.handleReset}
            onIncrement={this.handleIncrement}
            onDelete={this.handleDelete}
          />
        </main>

      </>
    );
  }
}

export default App;
```

> ```counters.jsx```

```js
import React, { Component } from 'react';
import Counter from './counter'

class Counters extends Component {

    render() {
        return (
            <>
                <button
                    onClick={this.props.onReset}
                    className="btn-primary btn-sm m-2">Reset</button>

                {this.props.counters.map(counter => (
                    <Counter
                        key={counter.id}
                        onIncrement={this.props.onIncrement}
                        onDelete={this.props.onDelete}
                        counter={counter}
                    />
                ))}
            </>
        );
    }
}

export default Counters;
```

> ```counter.jsx```

```js
import React, { Component } from 'react'

class Counter extends Component {

    state = {
        //value: this.props.counter.value,
        imgUrl: "https://cdn.pixabay.com/photo/2015/03/26/09/47/sky-690293_960_720.jpg",
        imgRandomUrl: "https://picsum.photos/200",
        tags: ['tag1', 'tag2', 'tag3']
    }

    styles = {
        stylesImg: {
            height: 200,
            borderWidth: 5,
            borderColor: 'black',
            borderStyle: 'solid',
        },
        stylesBtn: {
            borderRadius: 10 + 'px'
        }
    }

    // constructor(props) {
    //     super(props);
    //     //this.handleButton = this.handleButton.bind(this)
    // }

    render() {
        return (
            <>
                {/* <img style={this.styles.stylesImg} src={this.state.imgRandomUrl} alt="lorem" /> */}
                <span className={this.setClassBadge()} style={this.styles.stylesBtn}>{this.formatCount()}</span>

                <button
                    onClick={() => this.props.onIncrement(this.props.counter)}
                    className="btn btn-primary">
                    Click
                </button>

                <button
                    onClick={() => this.props.onDelete(this.props.counter)}
                    className="btn btn-danger sm-2 m-2">
                    Delete
                </button>

                {this.state.tags.length === 0 && "Please, create a new tag!"}
                {/* {this.renderTags()} */}
            </>
        )
    }

    renderTags() {
        if (this.state.tags.length === 0) return <p>There are not tags</p>

        return (<ul>
            {this.state.tags.map(tag => (
                <li key={tag.toString()}>{tag}</li>
            ))}
        </ul>);

    }

    setClassBadge() {
        let classes = "badge m-2 badge-";
        classes += (this.props.counter.value === 0) ? 'warning' : 'primary';
        return classes;
    }

    formatCount() {
        const value = this.props.counter.value;
        return value === 0 ? 'Zero' : value;
    }

}

export default Counter;
```

</details>

