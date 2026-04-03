```> 1️⃣ Initial State (Начальное состояние)```

```js
const initialState = {
  todos: [
    { id: 1, text: 'Изучить Redux', completed: false },
    { id: 2, text: 'Сделать проект', completed: true }
  ],
  filter: 'all' // 'all' | 'active' | 'completed'
};
```

```> 2️⃣ Actions (Действия)```

```js
// Типы действий (константы)
export const ActionTypes = {
  ADD_TODO: 'ADD_TODO',
  TOGGLE_TODO: 'TOGGLE_TODO',
  DELETE_TODO: 'DELETE_TODO',
  SET_FILTER: 'SET_FILTER'
};

// Action Creators (функции, создающие действия)
export const addTodo = (text) => ({
  type: ActionTypes.ADD_TODO,
  payload: {
    id: Date.now(),
    text,
    completed: false
  }
});

export const toggleTodo = (id) => ({
  type: ActionTypes.TOGGLE_TODO,
  payload: id
});

export const deleteTodo = (id) => ({
  type: ActionTypes.DELETE_TODO,
  payload: id
});

export const setFilter = (filter) => ({
  type: ActionTypes.SET_FILTER,
  payload: filter
});
```

```> 3️⃣ Reducer (Редьюсер)```

```js
import { ActionTypes } from './actions';

const initialState = {
  todos: [],
  filter: 'all'
};

function todosReducer(state = initialState, action) {
  switch (action.type) {
    
    case ActionTypes.ADD_TODO:
      return {
        ...state,
        todos: [...state.todos, action.payload] // Добавляем новую задачу
      };
    
    case ActionTypes.TOGGLE_TODO:
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed } // Переключаем статус
            : todo
        )
      };
    
    case ActionTypes.DELETE_TODO:
      return {
        ...state,
        todos: state.todos.filter(todo => todo.id !== action.payload) // Удаляем
      };
    
    case ActionTypes.SET_FILTER:
      return {
        ...state,
        filter: action.payload // Меняем фильтр
      };
    
    default:
      return state; // Если действие не распознано, возвращаем state как есть
  }
}

export default todosReducer;
```

```>4️⃣ Создание Store```

```js
import { createStore } from 'redux';
import todosReducer from './reducer';

const store = createStore(todosReducer);

export default store;
```

```>5️⃣ Использование в React-компоненте```

```js
import React, { useState } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { addTodo, toggleTodo, deleteTodo, setFilter } from './actions';

function TodoApp() {
  const [inputValue, setInputValue] = useState('');
  const dispatch = useDispatch();
  
  // Читаем состояние из Redux
  const todos = useSelector(state => state.todos);
  const filter = useSelector(state => state.filter);
  
  // Фильтруем задачи
  const filteredTodos = todos.filter(todo => {
    if (filter === 'active') return !todo.completed;
    if (filter === 'completed') return todo.completed;
    return true;
  });
  
  const handleAdd = () => {
    if (inputValue.trim()) {
      dispatch(addTodo(inputValue));
      setInputValue('');
    }
  };
  
  return (
    <div>
      <h1>Список задач</h1>
      
      {/* Поле ввода */}
      <input
        value={inputValue}
        onChange={(e) => setInputValue(e.target.value)}
        placeholder="Новая задача..."
      />
      <button onClick={handleAdd}>Добавить</button>
      
      {/* Фильтры */}
      <div>
        <button onClick={() => dispatch(setFilter('all'))}>Все</button>
        <button onClick={() => dispatch(setFilter('active'))}>Активные</button>
        <button onClick={() => dispatch(setFilter('completed'))}>Завершенные</button>
      </div>
      
      {/* Список задач */}
      <ul>
        {filteredTodos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => dispatch(toggleTodo(todo.id))}
            />
            <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
              {todo.text}
            </span>
            <button onClick={() => dispatch(deleteTodo(todo.id))}>
              Удалить
            </button>
          </li>
        ))}
      </ul>
      
      {/* Инфо */}
      <p>Всего задач: {todos.length}</p>
      <p>Завершено: {todos.filter(t => t.completed).length}</p>
    </div>
  );
}

export default TodoApp;
```