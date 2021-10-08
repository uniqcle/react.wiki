<details>
<summary>Get data from input</summary>

```js
import React from 'react'
import 'bootstrap/dist/css/bootstrap.css'

class App extends React.Component{
    constructor(props){
        super(props);
        this.state = {
            text: 'Hello',
            textInput : ''
        }
        this.showText = this.showText.bind(this)
     }

    showText(){
        console.log( 'work ')
        this.setState({text: 'hi'})
    }

    showTextInput =  e => {
        this.setState({textInput : e.target.value})
        console.log( e.target.value )
    }

    render(){
        return(
            <>
                <div className="container">
                    <button onClick={this.showText} className="btn btn-primary">Push 1</button>
                    <input
                        defaultValue={this.state.text}
                        onInput={this.showTextInput}
                    />

                    <h2>Lorem ipsum dolor.</h2>
                    <p>{this.state.textInput}</p>
                </div>
            </>
        );
    }
}

export default App;
```
</details>

<details>
<summary>Get data from form</summary>

```js
import React from 'react'
import 'bootstrap/dist/css/bootstrap.css'

class App extends React.Component{
    constructor(props){
        super(props);
        this.state = {
        }
     }

     submitForm = e => {
        e.preventDefault();
     }

    changeInput = e => {
        console.log(e.target.value)
        this.setState({
            [e.target.name] : e.target.value
        })
    }

    render(){
        return(
            <>
                <h2>{this.state.text}</h2>
                <form onSubmit={this.submitForm}>
                    <input type="text" name="name" onChange={this.changeInput}/>
                    <input type="number" name="age" onChange={this.changeInput}/>
                    <input type="submit" />
                </form>
                <div>{this.state.name} : {this.state.age}</div>
            </>
        );
    }
}

export default App;
```

</details>
