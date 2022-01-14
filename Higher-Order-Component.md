> ```App.js```

```js
import Movie from './hoc/Movie';

function App() {
  return (
    <div>
      <Movie id={1} />
    </div>
  );
}

export default App;
```

> ```Movie.jsx```

```js
import React, { Component } from 'react';
import withToolTip from './withTooltip';

class Movie extends Component {
    render() {
        return (
            <div>
                Movie
                {this.props.showTooltip && <div>Some tooltip</div>}
            </div>
        );
    }
}

export default withToolTip(Movie);
```

> ```withToolTip.jsx```

```js
import React from 'react'

function withTooltip(Component) {

    return class WithToolTip extends React.Component {
        state = { showTooltip: false }

        mouseOver = () => this.setState({ showTooltip: true })

        mouseOut = () => this.setState({ showTooltip: false })

        render() {
            return (
                <div onMouseOver={this.mouseOver} onMouseOut={this.mouseOut}>
                    <Component
                        {...this.props}
                        showTooltip={this.state.showTooltip} />
                </div>
            )
        }
    }
}

export default withTooltip; 
```