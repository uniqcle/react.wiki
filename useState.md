### ```useState```

> функциональный подход

```js
import React, {useState} from 'react'; 

function App() {

  const [likes, setLike ] = useState(1); 

  function increm(){
    setLike( likes + 1)
  }

  function decrem(){
    setLike( likes - 1)
  }

  return (
    <div className="App">
      <Article />

      <h3>{likes}</h3>

      <button onClick = {increm}>Increment</button>
      <button onClick = {decrem}>Decrement</button>
    </div>
  );
}

export default App;
```

```js
import React, {useState} from 'react'; 

export default function ButtonHook(){

    const [buttonText, setButtonText] = useState('Click with Hooks'); 

    return(
        <>
         <button onClick={()=> setButtonText('Clicked')}>{buttonText}</button>
        </>
    ); 
}
```


### ```setState```
```js
import React, {Component} from 'react';

class Article extends Component{
    state = {
        isOpen: false 
    }

    handleClic = () => {
        console.log('clicked')
        this.setState({
            isOpen: !this.state.isOpen
        }); 
    }
    
    render(){
        const {article, mystring, flag} = this.props;

        const body = this.state.isOpen && <section>{article.text}</section>
    

        return(
            <div>
                <h2>{article.title}</h2>
                <button onClick={this.handleClic}>
                    {this.state.isOpen ? 'close' : 'open'}
                </button>
                {body}
                <h4>{(new Date()).toDateString()}</h4>
                <span>{mystring}</span>
                <span>{flag}</span>
            </div>
        ); 
    }
}
```

```js
class App extends Component {
  constructor() {
    super();
    this.state = {
      activePlace: 0,
    };
  }
  render() {
    const activePlace = this.state.activePlace;
    return (
      <div className="App">
        {PLACES.map((place, index) => (
          <button
            key={index}
            onClick={() => {
              this.setState({ activePlace: index });
            }}
          >
              {place.name}
          </button>
        ))}
        <WeatherDisplay
          key={activePlace}
          zip={PLACES[activePlace].zip}
        />
      </div>
    );
  }
```