> handling form submittion, refs

```js
class LoginForm extends Component {
  state = {
    account: {
      username: "",
      password: "",
    },
  };

  username = React.createRef();

  handleSubmit = (e) => {
    e.preventDefault();
    const username = this.username.current.value;
    console.log("submitted ", username);
  };

  handleChange = ({ currentTarget: input }) => {
    const account = { ...this.state.account };
    account[input.name] = input.value;
    this.setState({ account });
  };

  render() {
    const { account } = this.state;

    return (
      <>
        <form onSubmit={this.handleSubmit}>
          <div className="form-group">
            <label htmlFor="username">Username</label>
            <input
              type="text"
              className="form-control"
              id="username"
              name="username"
              value={account.username}
              onChange={this.handleChange}
              ref={this.username}
              autoFocus
            />
          </div>
          <div className="form-group">
            <label htmlFor="password">Password</label>
            <input
              type="password"
              name="password"
              className="form-control"
              onChange={this.handleChange}
              value={account.password}
              id="password"
            />
          </div>
          <button type="submit" className="btn btn-primary">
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