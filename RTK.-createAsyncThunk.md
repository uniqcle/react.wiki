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