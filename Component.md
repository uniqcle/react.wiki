> Class Component

```js
import React from 'react'

class ClassCom extends React.Component{

    constructor(props){
       super(props);
       this.state = {
           count : 0
       }
    }

    buttonHandler = () => {
        let currentCount = this.state.count;
        currentCount++;
        this.setState({
            count: currentCount
        })

    }

    render(){
        return(
            <>
                <h2>{this.props.materila}</h2>
                <h2>{this.state.count}</h2>
                <button onClick={this.buttonHandler}>Click me!</button>
            </>
        )
    }
}

export default ClassCom;
```