```js
// 1. Ты создаешь асинхронное действие
const fetchUsers = createAsyncThunk('users/fetch', async () => {
  return await fetch('/api/users').then(r => r.json())
})

// 2. В слайсе через builder регистрируешь обработчики
extraReducers: (builder) => {
  builder.addCase(fetchUsers.fulfilled, (state, action) => {
    state.list = action.payload  // ← обработчик
  })
}

// 3. В компоненте вызываешь
dispatch(fetchUsers())

// 4. Что происходит внутри:
//    fetchUsers() возвращает Promise
//    → автоматически диспатчится fetchUsers.pending
//    → выполняется твоя async функция
//    → когда данные пришли, диспатчится fetchUsers.fulfilled с данными
//    → Redux видит этот action и вызывает ТВОЙ обработчик из builder
//    → state.list обновляется
```

### Полный пример с ```builder```

```js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit'

export const fetchUsers = createAsyncThunk('users/fetch', async () => {
  const res = await fetch('/api/users')
  return res.json()
})

const usersSlice = createSlice({
  name: 'users',
  initialState: { list: [], loading: false, error: null },
  reducers: {},
  extraReducers: (builder) => {  // ← builder приходит сюда
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.loading = true
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.loading = false
        state.list = action.payload
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.loading = false
        state.error = action.error.message
      })
  }
})
```

### ⏱ Жизненный цикл ```createAsyncThunk``` (строго по порядку)

Когда ты делаешь ```dispatch(fetchUser(42))```, происходит ровно это:

```js
0ms   → dispatch({ type: 'pending',   payload: undefined, meta: { arg: 42 } })
...   → ждём fetch()...
500ms → dispatch({ type: 'fulfilled', payload: {id: 1, name: 'Ivan'}, meta: { arg: 42 } })
ИЛИ
500ms → dispatch({ type: 'rejected',  error: { message: '...' }, meta: { arg: 42 } })
```

📦 Как правильно обработать все 3 состояния в ```builder```

```js
extraReducers: (builder) => {
  builder
    // 🔹 1. PENDING: Запрос начался
    .addCase(fetchUser.pending, (state, action) => {
      state.loading = true;
      state.error = null;
      
      // 📥 Твои входные данные лежат тут:
      const userId = action.meta.arg; 
      console.log('Начинаем загрузку пользователя:', userId);
    })

    // 🔹 2. FULFILLED: Запрос завершился успешно
    .addCase(fetchUser.fulfilled, (state, action) => {
      state.loading = false;
      state.user = action.payload; // ← вот твой return из async-функции
    })

    // 🔹 3. REJECTED: Произошла ошибка
    .addCase(fetchUser.rejected, (state, action) => {
      state.loading = false;
      // Если использовал rejectWithValue → данные в action.payload
      // Если обычный throw/error → в action.error.message
      state.error = action.payload?.message || action.error.message;
    });
}
```

#### ❓ "А если мне нужно передать какие-то данные именно в pending?"

Ты не можешь положить туда результат fetch (его ещё нет), но у тебя есть два рабочих способа передать дополнительные данные:

✅ **Способ 1: Использовать meta.arg (рекомендуется)**

Всё, что ты кладёшь в ```dispatch(fetchUser(...))```, автоматически попадает в ```action.meta.arg``` во всех трёх экшенах.

```js
// Вызываешь с объектом:
dispatch(fetchUser({ id: 42, showNotifications: true }));

// В pending получаешь:
.addCase(fetchUser.pending, (state, action) => {
  state.loading = true;
  state.showNotifications = action.meta.arg.showNotifications; // ✅
});
```

✅ **Способ 2: Отдельный обычный экшен ДО thunk**

```js
dispatch(setPendingConfig({ source: 'profile-page' }));
dispatch(fetchUser(42));
```

### createAsyncThunk создает actions автоматически

```js
// Ты пишешь это:
const fetchUsers = createAsyncThunk('users/fetch', async () => {
  const response = await fetch('/api/users');
  return response.json();
});

// А createAsyncThunk за тебя создает ЭТИ actions:
console.log(fetchUsers.pending());   // { type: 'users/fetch/pending' }
console.log(fetchUsers.fulfilled([{id: 1}])); // { type: 'users/fetch/fulfilled', payload: [{id: 1}] }
console.log(fetchUsers.rejected('Error'));    // { type: 'users/fetch/rejected', error: { message: 'Error' } }
```

### И эти ```actions``` обрабатываются в ```extraReducers```

```js
const usersSlice = createSlice({
  name: 'users',
  initialState: { list: [], status: 'idle' },
  reducers: {}, // обычные actions
  extraReducers: (builder) => {
    // Вот здесь мы "ловимо" те actions, которые createAsyncThunk создал
    builder
      .addCase(fetchUsers.pending, (state) => {
        // Этот reducer сработает на экшен { type: 'users/fetch/pending' }
        state.status = 'loading';
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        // Этот reducer сработает на экшен { type: 'users/fetch/fulfilled', payload: [...] }
        state.status = 'success';
        state.list = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        // Этот reducer сработает на экшен { type: 'users/fetch/rejected', error: {...} }
        state.status = 'error';
        state.error = action.error.message;
      });
  }
});
```

### Полный цикл (что происходит по шагам)

```js
// 1. Ты диспатчишь thunk
dispatch(fetchUsers());

// 2. createAsyncThunk внутри себя автоматически диспатчит:
dispatch(fetchUsers.pending()); // <- action, который создал createAsyncThunk

// 3. Выполняется твой асинхронный код
const data = await fetch('/api/users'); // получили данные

// 4. Когда промис завершился успешно — createAsyncThunk диспатчит:
dispatch(fetchUsers.fulfilled(data)); // <- action, который создал createAsyncThunk

// 5. extraReducers "слушает" эти action и обновляет state
```