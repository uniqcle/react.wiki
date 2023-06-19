```js
//import React from 'react';
import ReactDOM from 'react-dom/client';

const Header = () => {
  return <h1>Список дел!!!</h1>
}

// const UserLogin = () => {
//   const isLoggedIn = false;

//   const loggeIn = <p>Hello, user</p>;
//   const notLoggeIn = <a href="#">Log in</a>;

//   return isLoggedIn ? loggeIn : notLoggeIn;
// }

const UserLogin = () => {
  return <a href="#">Log in</a>
}

const UserGreeting = (props) => {
  return <p>Hello, {props.name}</p>
}

const List = () => {
  const items = [
    { id: 0, title: 'Проснуться пораньше' },
    { id: 1, title: 'Сделать зарядку' },
    { id: 2, title: 'Выпить кофе' },
    { id: 3, title: 'Написать React приложение' }
  ];

  const renderItems = items.map(item => <li key={item.id}>{item.title}</li>)

  return (
    <ul>
      {renderItems}
    </ul>
  )
}

const Footer = () => {
  return (<footer>
    <input type="text" placeholder="Новая задача" />
    <input type="submit" value="Добавить" />
  </footer>)
}

const App = () => {
  const isLoggedIn = true;
  const name = 'Andrey';

  return (
    <div>

      {isLoggedIn ? <UserGreeting name={name} /> : <UserLogin />}

      <Header />

      <List />

      <Footer />
    </div>
  )
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <App />
);
```