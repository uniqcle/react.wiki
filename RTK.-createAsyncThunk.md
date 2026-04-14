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