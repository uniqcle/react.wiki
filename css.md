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
