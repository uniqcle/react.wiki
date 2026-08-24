Аналогия перед кодом:
* **Store (Хранилище)** — это сам кошелек.
* **Action (Действие)** — это записка: "Положи 100 рублей" или "Сними 50 рублей".
* **Reducer (Редьюсер)** — это банковский работник. Он читает записку (Action), смотрит на текущий баланс и пересчитывает его.
* **Dispatch (Диспатч)** — это процесс передачи записки работнику.

**Шаг 1. Создаем "Кошелек" (Slice)**

В Redux Toolkit мы создаем **Slice (слайс)**. Это кусочек состояния, который содержит в себе и данные, и логику их изменения (редьюсеры), и сами действия (экшены).

Файл ```walletSlice.js```:

```js
import { createSlice } from '@reduxjs/toolkit';

// Создаем слайс "кошелек"
const walletSlice = createSlice({
  name: 'wallet', // Имя (нужно для обращения к нему)
  initialState: { balance: 0 }, // Начальное состояние (баланс = 0)
  
  // Здесь живут "работники" (редьюсеры) и "записки" (экшены)
  reducers: {
    // Действие: пополнить баланс. action.payload - это сумма, которую мы передадим
    deposit: (state, action) => {
      state.balance += action.payload; 
      // В RTK можно менять state напрямую, под капотом используется библиотека Immer
    },
    // Действие: снять с баланса
    withdraw: (state, action) => {
      state.balance -= action.payload;
    }
  }
});

// Экспортируем "записки" (экшены), чтобы компоненты могли их отправлять
export const { deposit, withdraw } = walletSlice.actions;

// Экспортируем самого "работника" (редьюсер)
export default walletSlice.reducer;
```

**Шаг 2. Собираем "Кошельки" в одно "Хранилище" (Store)**

Теперь нужно создать главный объект, который будет хранить все наши слайсы.

Файл ```store.js```:

```js
import { configureStore } from '@reduxjs/toolkit';
import walletReducer from './walletSlice'; // Импортируем нашего работника

export const store = configureStore({
  reducer: {
    // Регистрируем слайс. Ключ 'wallet' — это то имя, по которому мы будем к нему обращаться
    wallet: walletReducer, 
    // Сюда можно добавить другие слайсы: user: userReducer, cart: cartReducer и т.д.
  },
});
```

**Шаг 3. Подключаем Хранилище к React**

Чтобы все компоненты React могли "видеть" наш Redux, нужно обернуть приложение в специальный ```<Provider>```.

Файл ```index.js``` (точка входа):

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux'; // Import из пакета react-redux
import { store } from './store';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  // Оборачиваем всё приложение в Provider и передаем ему наше хранилище
  <Provider store={store}>
    <App />
  </Provider>
);
```

**Шаг 4. Используем в компонентах!**

Теперь в любом компоненте мы можем использовать два главных хука из ```react-redux```:

* ```useSelector``` — чтобы читать данные из хранилища.
* ```useDispatch``` — чтобы отправлять действия (менять данные).

Файл ```App.js```:




