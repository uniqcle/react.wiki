```js
Mount // instance of component is created and inserted into the DOM
constructor
render
componentDidMount

Update // the state/props are changed
render
componentDidUpdate

Unmount // removed from the DOM
componentWillUnmount
```

### Mounting Phase
```this.setState()``` can only be called when a component is rendered and placed in the DOM.

```
App - Contstructor
App - Rendered 
Navbar - Rendered 
Checkers - Rendered 
Checker - Rendered
App - Mounted
```

### Updated Phase

the state or props of a component changes

```
Updating Phase

App - Rendered 
Navbar - Rendered 
Checkers - Rendered 
Checker - Rendered
App - Updated
```

```js
...
  componentDidUpdate(prevProps, prevState) {
    console.log('App - Updated')
    console.log(prevProps)
    console.log(prevState)
    // if (prevState.counter.value !== this.state.counter.value)
    //ajax call
  }
```

### Unmounting Phase

Called just before a component is removed from the DOM. 

```
App - Rendered 
Navbar - Rendered 
Checkers - Rendered 
Checker - Rendered
Checker - Unmount
App - Updated
```

```js
...
    componentWillUnmount() {
        console.log('Checker - Unmount')
    }
```

### Life Cycle 

```js
import React from 'react'; 

 class Test1 extends React.Component{
     constructor(props){
        console.clear(); 
        console.log('constructor')
        super(); 
        this.state = ({
            s1: 0
        })
     }

    //При перерисовки проверяет не изменились ли стейты. Запускается каждый раз при перерисовки 
    //В отличие от конструктора, кот. запускается 1 раз. 
    static getDerivedStateFromProps(props, state){
        console.log( 'getDerivedStateFromProps' )
     
        return null; //смотрим что лежит в пропсках и изменяем его при необходимости
        // return ({
        //     s1: props.arg
        // }); 
    }

    //component был закончил отрисовку. Первый раз отрисовал render. 
    componentDidMount(){
        console.log('component did mount')
    }

    //component был обновлен после отрисовки. После каждого обновления
    componentDidUpdate(){
        console.log('component did update')
    }

    buttonHandler = () => {
        console.log('button handler')
        let newState = this.state.s1; 
        newState++; 
        this.setState({s1:newState})
    }

    render(){
        console.log( 'render before return')
        return(
            <>
            <div>
                {console.log('render in return')}
            </div>
            
            <button onClick={this.buttonHandler}>Push</button>
            <div>{this.state.s1}</div>
            </>
        )
    }
 }

 export default Test1; 
```