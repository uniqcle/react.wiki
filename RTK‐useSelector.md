```js
import { configureStore, createSlice } from "@reduxjs/toolkit"

const counterSlice = createSlice({
  name: "counter",
  initialState: { count: 0 },
  reducers: {
    increment(state) {
      state.count += 1
    }
  }
})

const store = configureStore({
  reducer: counterSlice.reducer
})

store.dispatch(counterSlice.actions.increment())

console.log(store.getState()) // { count: 1 }
```


### Разные способы написания (все правильные):

```js
// Способ 1: стрелочная функция (самый популярный)
const users = useSelector((state) => state.list)

// Способ 2: обычная функция
const users = useSelector(function(state) {
  return state.list
})

// Способ 3: вынести функцию отдельно (для переиспользования)
const selectUsers = (state) => state.list
const users = useSelector(selectUsers)

// Способ 4: несколько значений
const { list, loading } = useSelector((state) => ({
  list: state.list,
  loading: state.loading
})) 
```

Если нужно достать значение с условием:

```js
// Тоже работает - это все еще функция
const activeUsers = useSelector((state) => 
  state.users.filter(user => user.isActive)
)

const userName = useSelector((state) => 
  state.users.find(user => user.id === userId)?.name
)
```

