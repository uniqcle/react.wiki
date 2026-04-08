Context — это сквозной канал данных внутри React-дерева.

1. Создаёшь: ```createContext()```
2. Раздаёшь: ```<Provider value={...}>```
3. Читаешь: ```useContext()```

```js
import React, { createContext, useContext, useState } from 'react';

// 1️⃣ Создаём Context
const ThemeContext = createContext();

// 2️⃣ Создаём Provider (компонент-обёртку)
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  const toggleTheme = () => {
    setTheme(theme === 'light' ? 'dark' : 'light');
  };

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3️⃣ Создаём хук для удобного использования (опционально)
function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme должен использоваться внутри ThemeProvider');
  }
  return context;
}

// 4️⃣ Используем в компонентах
function Button() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <button 
      onClick={toggleTheme}
      style={{ background: theme === 'light' ? '#fff' : '#333' }}
    >
      Переключить тему
    </button>
  );
}

function Header() {
  const { theme } = useTheme();
  
  return (
    <header style={{ background: theme === 'light' ? '#eee' : '#222' }}>
      <h1>Сейчас тема: {theme}</h1>
      <Button />
    </header>
  );
}

// 5️⃣ Обёртываем приложение в Provider
function App() {
  return (
    <ThemeProvider>
      <Header />
      <Button />
    </ThemeProvider>
  );
}

export default App;
```