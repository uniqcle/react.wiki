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


//Вставка элемента
{title2}
{cE('input', {})}
{paragraph}
```