> Class Component

```js
import React from 'react'

class ClassCom extends React.Component{

    constructor(props){
       super(props);
       this.state = {
           count : 0,
           comment: []
       }
       this.myref = React.createRef();
    }

    buttonHandler = () => {
        let currentCount = this.state.count;
        currentCount++;
        this.setState({
            count: currentCount
        })

    }

    addComment = () => {
        let comment = this.myref.current.value;
        let comments = this.state.comment;
        comments.push(comment)
        this.setState({
            'comments' : comments
        })
        this.myref.current.value = ''
    }

    render(){
        return(
            <>
                <h2>{this.props.materila}</h2>
                <h2>{this.state.count}</h2>
                <button onClick={this.buttonHandler}>Click me!</button>

                <textarea ref={this.myref}></textarea>
                <button onClick={this.addComment}>add comment</button>

                <div>
                    <ul>{this.state.comment.map(item=><li key={new Date.now()}>{item}</li>)}</ul>
                </div>
            </>
        )
    }
}

export default ClassCom;
```