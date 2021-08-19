```js
import React, {Component} from 'react'

class Test1 extends Component{
    constructor(props){
        super(props); 
        console.clear(); 
        console.log('constructor')
        
        this.state = {
            s1: props.arg
        }
    }

    //В отличие от конструктора, кот. запускается 1 раз. 
    // getDerivedStateFromProps Запускается каждый раз при перерисовки
    static getDerivedStateFromProps(props, state){
        console.log( 'getDerivedStateFromProps' )
     
        return null; //смотрим что лежит в пропсках и изменяем его при необходимости
        // return ({
        //     s1: props.arg
        // }); 
    }

    //запросы к серверу
    componentWillMount(){
        console.log('component will mount')
    }

    //component был закончил отрисовку. Первый раз отрисовал render. 
    componentDidMount(){
        console.log('component did mount')
    }

    //component был обновлен после отрисовки. После каждого обновления
    componentDidUpdate(){
        console.log('component did update')
    }


    buttonHandler = ()=>{
        let val = this.state.s1; 
        val++; 
        this.setState({
            s1: val 
        }); 
    }

    render(){
        console.log('render 1')
        return(
            <div>  
                <h1>{this.state.s1}</h1>
            <button onClick = {this.buttonHandler}> push</button>
            {console.log('render 2')}
            </div>
             
        ); 
    }
}

export default Test1
```