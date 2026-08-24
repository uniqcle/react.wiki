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

```js
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
// Импортируем наши "записки" (экшены) из слайса
import { deposit, withdraw } from './walletSlice'; 

function App() {
  // 1. Читаем состояние. 
  // state.wallet.balance означает: зайди в хранилище (state), 
  // найди слайс 'wallet' (из шага 2) и возьми поле 'balance'
  const balance = useSelector((state) => state.wallet.balance);
  
  // 2. Получаем функцию dispatch, чтобы отправлять действия
  const dispatch = useDispatch();

  return (
    <div style={{ padding: '20px' }}>
      <h1>Твой баланс: {balance} руб.</h1>
      
      <button onClick={() => dispatch(deposit(100))}>
        Пополнить на 100 ₽
      </button>
      
      <button onClick={() => dispatch(withdraw(50))}>
        Снять 50 ₽
      </button>
    </div>
  );
}

export default App;
```

**Как это работает вместе (по шагам):**

* Пользователь нажимает кнопку "Пополнить на 100 ₽".
* Срабатывает onClick, который вызывает dispatch(deposit(100)).
* dispatch берет объект действия { type: 'wallet/deposit', payload: 100 } и отдает его в Store.
* Store передает это действие в Reducer (walletReducer).
* Reducer смотрит на type, понимает, что это deposit, берет текущий balance (например, 0), прибавляет payload (100) и возвращает новое состояние { balance: 100 }.
* Store сохраняет новое состояние.
* React (благодаря useSelector) понимает, что данные изменились, и автоматически перерисовывает компонент <App>, показывая новый баланс.

