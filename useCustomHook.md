```js
import { useState, useEffect } from "react";
import { Container } from "react-bootstrap";
import "./App.css";


function useInputValidate(initialValue) {
  const [value, setValue] = useState(initialValue); 

  const onChange = e => {
    setValue(e.target.value)
  }

  const inputValidate = () => {
    return value.search(/\d/) > 0;
  };

  //return { value: value, onChange: onChange };
  return { value, onChange, inputValidate }
}

const Form = () => {
  // const [text, setText] = useState("");
  // const [textArea, setTextArea] = useState("")
  const input = useInputValidate(''); 
  const textArea = useInputValidate(''); 


  const colorInput = input.inputValidate() ? 'text-danger' : null; 
  const colorTextArea = textArea.inputValidate() ? 'text-danger' : null; 

  return (
    <Container>
      <form className="w-50 border mt-5 p-3 m-auto">
        <div className="mb-3">
          <input
            value={`${input.value} / ${textArea.value}`}
            type="text"
            className="form-control mt-30"
            readOnly
          />

          <label htmlFor="exampleFormControlInput1" className="form-label mt-3">
            Email address
          </label>
          <input
            onChange={input.onChange}
            type="email"
            value={input.value}
            className={`form-control ${colorInput}`}
            id="exampleFormControlInput1"
            placeholder="name@example.com"
          />
        </div>
        <div className="mb-3">
          <label htmlFor="exampleFormControlTextarea1" className="form-label">
            Example textarea
          </label>
          <textarea
            onChange={textArea.onChange}
            className={`form-control ${colorTextArea}`}
            id="exampleFormControlTextarea1"
            rows="3"
          ></textarea>
        </div>
      </form>
    </Container>
  );
};

function App() {
  return <Form />;
}

export default App;
```

<details>
<summary> useCounter </summary> 

```js
const useCounter = (initialCounter) => {
     const [counter, setCounter] = React.useState(initialCounter)
  
      const incCounter = () => {
      if (counter < 50) {
        setCounter(counter => counter + 1)
      }
    }

    const decCounter = () => {
      if (counter > -50) {
        setCounter(counter => counter - 1)
      }
    }

    const rndCounter = () => {
      setCounter(+(Math.random() * (50 - -50) + -50).toFixed(0))
    }

    const resetCounter = () => {
      setCounter(0)
    }
    
    return {
      counter, incCounter, decCounter, rndCounter, resetCounter
    }
}



const Counter = (props) => {
    const {counter, incCounter, decCounter, rndCounter, resetCounter} = useCounter(props.counter);

    return (
      <div className="component">
        <div className="counter">{counter}</div>
        <div className="controls">
          <button onClick={incCounter}>INC</button>
          <button onClick={decCounter}>DEC</button>
          <button onClick={rndCounter}>RND</button>
          <button onClick={resetCounter}>RESET</button>
        </div>
      </div>
    )
}

const RndCounter = (props) => {
   const {counter, rndCounter, resetCounter} = useCounter(props.counter);

    return (
      <div className="component">
        <div className="counter">{counter}</div>
        <div className="controls">
          <button onClick={rndCounter}>RND</button>
          <button onClick={resetCounter}>RESET</button>
        </div>
      </div>
    )
}

const App = () => {
    return (
        <>
            <Counter counter={0}/>
            <RndCounter counter={5}/>
        </>
    )
}

ReactDOM.render(<App />, document.getElementById('app'));
```

</details> 