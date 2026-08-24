**Аналогия: Заказ пиццы**

Представь, что ты хочешь получить данные пользователя с сервера. Это как заказать пиццу:

* Ты звонишь в пиццерию (отправляешь запрос).
* Ты ждешь (статус: loading).
* Курьер привозит пиццу (успех, статус: succeeded, данные сохраняются).
* Или пиццерия закрыта / курьер попал в пробку (ошибка, статус: failed).

Чтобы Redux мог "ждать" ответа от сервера, используется специальный посредник (middleware) — Redux Thunk. А в современном Redux Toolkit (RTK) есть встроенная функция createAsyncThunk, которая делает всю эту рутину за нас.

**Шаг 1. Создаем "курьера" (createAsyncThunk)**

Мы создаем функцию, которая сходит на сервер, дождется ответа и вернет результат.

Файл ```userSlice.js```:

```js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

// 1. Создаем асинхронную функцию. 
// Первый аргумент - уникальное имя, второй - сама функция запроса.
export const fetchUserData = createAsyncThunk(
  'user/fetchUserData', 
  async (userId, thunkAPI) => {
    try {
      // Имитация запроса к серверу
      const response = await fetch(`https://api.example.com/users/${userId}`);
      const data = await response.json();
      return data; // То, что мы вернем, станет payload в редьюсере
    } catch (error) {
      // Если произошла ошибка, отклоняем промис и передаем текст ошибки
      return thunkAPI.rejectWithValue(error.message); 
    }
  }
);

// 2. Создаем слайс
const userSlice = createSlice({
  name: 'user',
  // 3. Начальное состояние. Обязательно добавляем поля для статуса и ошибки!
  initialState: {
    data: null,
    status: 'idle', // Статусы: 'idle' (ожидание), 'loading', 'succeeded', 'failed'
    error: null,
  },
  reducers: {
    // Здесь живут обычные синхронные действия (если они нужны)
  },
  
  // 4. extraReducers обрабатывают жизненный цикл асинхронного запроса
  extraReducers: (builder) => {
    builder
      // Запрос начался (мы нажали кнопку "Заказать")
      .addCase(fetchUserData.pending, (state) => {
        state.status = 'loading';
        state.error = null; // Сбрасываем старую ошибку
      })
      // Запрос завершился успешно (пиццу привезли)
      .addCase(fetchUserData.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.data = action.payload; // Сохраняем данные, которые вернул fetchUserData
      })
      // Запрос завершился с ошибкой (пиццерия закрыта)
      .addCase(fetchUserData.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload; // Сохраняем текст ошибки
      });
  },
});

export default userSlice.reducer;
```

**Что здесь происходит?**

```createAsyncThunk``` автоматически генерирует три обычных действия (экшена): ```pending```, ```fulfilled``` и ```rejected```. А блок ```extraReducers``` позволяет нашему слайсу "подслушивать" эти действия и менять статус в зависимости от того, на каком этапе находится запрос.


**Шаг 2. Используем в компоненте**


Теперь, когда у нас есть асинхронное действие, мы можем вызвать его в компоненте через ```dispatch```. Да, ```dispatch``` умеет принимать не только объекты, но и функции (благодаря Thunk)!

Файл ```UserProfile.js```:

```js
import React, { useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { fetchUserData } from './userSlice';

function UserProfile({ userId }) {
  const dispatch = useDispatch();
  
  // Читаем состояние из хранилища
  const { data: user, status, error } = useSelector((state) => state.user);

  // Запускаем запрос при монтировании компонента
  useEffect(() => {
    if (status === 'idle') {
      // Отправляем асинхронное действие! Передаем userId как аргумент
      dispatch(fetchUserData(userId));
    }
  }, [dispatch, status, userId]);

  // Рендерим интерфейс в зависимости от статуса загрузки
  if (status === 'loading') {
    return <div>Загрузка профиля...</div>; // Крутится спиннер
  }
  
  if (status === 'failed') {
    return <div style={{color: 'red'}}>Ошибка: {error}</div>;
  }
  
  if (status === 'succeeded' && user) {
    return (
      <div>
        <h1>Привет, {user.name}!</h1>
        <p>Email: {user.email}</p>
      </div>
    );
  }
  
  return null;
}

export default UserProfile;
```

**Как это работает по шагам:**

* Компонент монтируется, status равен ```'idle'```.

* Срабатывает ```useEffect```, который вызывает ```dispatch(fetchUserData(123))```.

* ```fetchUserData``` начинает выполняться. Redux Toolkit автоматически отправляет действие ```fetchUserData.pending```.

* Срабатывает ```extraReducers.pending```, статус меняется на ```'loading'```. Компонент перерисовывается и показывает "Загрузка...".

* Запрос к серверу завершается. Если успешно, отправляется ```fetchUserData.fulfilled``` с данными. Если ошибка — ```fetchUserData.rejected``` с текстом ошибки.

* Срабатывает соответствующий кейс в ```extraReducers```, статус меняется на ```'succeeded'``` или ```'failed'```, данные/ошибка сохраняются в стейт.

* Компонент перерисовывается и показывает либо профиль пользователя, либо текст ошибки.

