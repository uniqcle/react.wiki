* [Login Form](https://github.com/uniqcle/react/wiki/Forms#login-form)
* [Validate with Joi](https://github.com/uniqcle/react/wiki/Forms#validate-with-joi)
* [Get Data from Forms](https://github.com/uniqcle/react/wiki/Forms#get-data-from-forms)

### Login Form

```js
import React, { Component } from "react";
import Joi from 'joi-browser'
import Input from "../components/input";


class LoginForm extends Component {
  state = {
    account: {
      username: "",
      password: "",
    },
    errors: {},
  };


  schema = {
    username: Joi.string().required().label("Username"),
    password: Joi.string().required().label("Password")
  }



  validate = () => {
    const options = { abortEarly: false }
    const { error } = Joi.validate(this.state.account, this.schema, options)
    if (!error) return null;

    const errors = {}
    for (let item of error.details)
      errors[item.path[0]] = item.message;
    return errors;

    // const { account } = this.state;
    // const errors = {};
    // if (account.username.trim() === "")
    //   errors.username = "Username is required...";
    // if (account.password.trim() === "")
    //   errors.password = "Password is required...";
    // return Object.keys(errors).length === 0 ? null : errors;
  };

  handleSubmit = (e) => {
    e.preventDefault();
    //const username = this.username.current.value;
    //console.log("submitted ", e.currentTarget);
    const errors = this.validate();
    this.setState({ errors: errors || {} });
    if (errors) return;

    //call the server
    console.log("submitting...");
  };

  validateProperty = ({ name, value }) => {
    const obj = { [name]: value }
    const schema = { [name]: this.schema[name] }
    const { error } = Joi.validate(obj, schema)
    return error ? error.details[0].message : null;

    // if (name === "username") {
    //   if (value.trim() === "") return "Username is required"
    //   //
    // }
    // if (name == "password") {
    //   if (value.trim() === "") return "Password is required"
    // }
  }

  handleChange = ({ currentTarget: input }) => {

    const errors = { ...this.state.errors }
    const errorMessage = this.validateProperty(input);
    if (errorMessage) errors[input.name] = errorMessage;
    else delete errors[input.name]

    const account = { ...this.state.account };
    account[input.name] = input.value;
    this.setState({ account });
  };

  render() {
    const { account, errors } = this.state;

    return (
      <>
        <form onSubmit={this.handleSubmit}>
          <Input
            name="username"
            value={account.username}
            onChange={this.handleChange}
            label="Username"
            error={errors.username}
          />

          <Input
            name="password"
            value={account.password}
            onChange={this.handleChange}
            label="Password"
            error={errors.password}
          />

          <button type="submit" className="btn btn-primary" disabled={this.validate()} >
            Submit
          </button>
        </form>
      </>
    );
  }
}

export default LoginForm;
```

### Validate with Joi

```
npm i joi-browser@13.4
```
```js
import Joi from 'joi-browser'

class LoginForm extends Component {
  state = {
    account: {
      username: "",
      password: "",
    },
    errors: {},
  };
schema = {
  username: Joi.string().required().label("Username"),
  password: Joi.string().required().label("Password")
}

validate = () => {
  const options = { abortEarly: false }
  const { error } = Joi.validate(this.state.account, this.schema, options)
  if (!error) return null;

  const errors = {}
  for (let item of error.details)
    errors[item.path[0]] = item.message;
  return errors;
};

handleSubmit = (e) => {
  e.preventDefault();
  const errors = this.validate();
...
```

### Get Data from Forms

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
