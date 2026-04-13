### 📦 Шаг 1. Установка

```js
npm install @reduxjs/toolkit react-redux
```
* ```@reduxjs/toolkit``` — официальная утилита для создания Store, Slice, Thunk и т.д.

* ```react-redux``` — биндинги для React (хуки ```useSelector```, ```useDispatch```, компонент ```Provider```).

### 🧩 Шаг 2. Создание Slice (Actions + Reducer)

В RTK не нужно писать Actions и Reducers вручную. ```createSlice``` генерирует их автоматически.

> ```src/features/counter/counterSlice.js```

```js
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',           // префикс для типов экшенов: "counter/increment"
  initialState: { value: 0 }, // начальное состояние
  reducers: {
    increment: (state) => {
      state.value += 1; // ✅ RTK использует Immer: "мутация" безопасна и превращается в новый объект
    },
    decrement: (state) => {
      state.value -= 1;
    },
    reset: () => ({ value: 0 }), // можно вернуть полностью новое состояние
  },
});

// Экспортируем созданные экшены и редюсер
export const { increment, decrement, reset } = counterSlice.actions;
export default counterSlice.reducer;
```

### 🗄 Шаг 3. Создание Store

> ```src/store/index.js```

```js
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from '../features/counter/counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer, // ключ `counter` → `state.counter` в компонентах
    // сюда можно добавлять другие slices: auth, posts, theme и т.д.
  },
});

// Для TypeScript (опционально)
// export type RootState = ReturnType<typeof store.getState>;
// export type AppDispatch = typeof store.dispatch;
```

💡 ```configureStore``` автоматически:

*  Подключает Redux DevTools

*  Добавляет redux-thunk для асинхронности

*  Включает проверку на случайные мутации в dev-режиме

### 🔌 Шаг 4. Подключение Store к React-приложению

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import { store } from './store';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

```Provider``` делает Store доступным всему дереву компонентов через Context API.

### 🖥 Шаг 5. Использование в компоненте

```js
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, reset } from '../features/counter/counterSlice';

export default function Counter() {
  // Читаем состояние
  const count = useSelector((state) => state.counter.value);
  // Получаем функцию dispatch
  const dispatch = useDispatch();

  return (
    <div>
      <h2>Счётчик: {count}</h2>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>−</button>
      <button onClick={() => dispatch(reset())}>Сброс</button>
    </div>
  );
}
```

📁 Рекомендуемая структура проекта

```
src/
├── features/
│   └── counter/
│       └── counterSlice.js
├── store/
│   └── index.js
├── components/
│   └── Counter.jsx
└── App.jsx
```