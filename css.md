### import packages

```js
import 'bootstrap/dist/css/bootstrap.css'
import 'font-awesome/css/font-awesome.css'
```

### Inline styles
```css
<h1 className="display-3 " style={{textAlign: 'center'}}>App Name</h1> 
...
```
### Styles in components

```js
import MyButton from './components/UI/button/MyButton'
...
<MyButton disabled> create post </MyButton>
...
```

> ```./components/UI/button/MyButton``` компонент UI

```js
import React from 'react'
import classes from './MyButton.module.css'

const MyButton = ({children, ...props}) => {
    return(
        <button {...props} className={classes.my_btn}>
            {children}
        </button>
    ); 
}

export default MyButton; 
```

```MyButton.module.css```

```css
.my_btn{
    padding: 5px 20px; 
    color: green; 
    background: transparent;
    cursor: pointer; 
}
```

### Bootstrap 
```js
import 'bootstrap/dist/css/bootstrap.min.css';
...
```

> ```components/count.jsx```
```js
import React, { Component } from 'react'

class Count extends Component {
    state = {
        count: 0,
        imgUrl: "https://cdn.pixabay.com/photo/2015/03/26/09/47/sky-690293_960_720.jpg",
        imgRandomUrl: "https://picsum.photos/200"
    }

    styles = {
        stylesImg: {
            height: 200,
            borderWidth: 5,
            borderColor: 'black',
            borderStyle: 'solid',
            borderWidth: 20 + 'px',
        },
        stylesBtn: {
            borderRadius: 10 + 'px'
        }
    }


    render() {
        return (
            <>
                <img style={this.styles.stylesImg} src={this.state.imgRandomUrl} alt="lorem" />
                <span className={this.setClassBadge()} style={this.styles.stylesBtn}>{this.formatCount()}</span>
                <button className="btn btn-primary">Click</button>
            </>
        )
    }

    setClassBadge() {
        let classes = "badge m-2 badge-";
        classes += (this.state.count === 0) ? 'warning' : 'primary';
        return classes;
    }

    formatCount() {
        const { count } = this.state;
        return count === 0 ? 'Zero' : count;
    }

}

export default Count;
```