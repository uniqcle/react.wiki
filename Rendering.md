### Elements

```js
const title = React.createElement('h1', {}, 'Cart Title'); 
  
  const title2 = React.createElement('h2', {
    'color': 'red', 
    'style': {
      'color': 'blue', 
      'background' : 'orange'
    }, 
    'id' : 5422, 
    'className': "active, row"
  }, 'Title 2'); 

  const cE = React.createElement; 
  const span = cE('span', {}, 'spanning')
  const paragraph = cE('p', {}, span)

const p1 = React.createElement('p', {key: 'p1'}, 'hi'); 
const p2 = React.createElement('p', {key: 'p2'}, 'world'); 
const div = React.createElement('div', {}, [p1, p2])

const ul = React.createElement('ul', {})


const buttonHandler =() => {
  let currentValue = inputRef.current.value; 
  if(currentValue === '') return false; 
  const li = React.createElement('li', {key : currentValue.toString()}, currentValue); 
  setListItems( li ) 

}

//Вставка элемента
{title2}
{cE('input', {})}
{paragraph}
```

### Lists

```js
class Count extends Component {
    state = {
...
        tags: ['tag1', 'tag2', 'tag3']
    }
...


    render() {
        return (
            <>
...
                <ul>
                    {this.state.tags.map(tag => (
                        <li key={tag.toString()}>{tag}</li>
                    ))}
                </ul>
            </>
        )
    }
...
```

### Conditional Rendering

```js
    render() {
        return (
            <>
                {this.state.tags.length === 0 && "Please, create a new tag!"}
                {this.renderTags()}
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
```