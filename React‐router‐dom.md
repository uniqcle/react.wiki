> ```App.js```

```js
import React from "react";
// Импортируем инструменты из библиотеки
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";
import Layout from "./Layout";
import Dashboard from "./Dashboard";
// 1. Создаем простые компоненты-страницы
function Home() {
    return <h1>🏠 Главная страница</h1>;
}

function About() {
    return <h1>ℹ️ О нас</h1>;
}

function Contact() {
    return <h1>📞 Контакты</h1>;
}

function DashboardHome() {
    return <h1>📞 Dashboard...</h1>;
}

function Settings() {
    return <h1>📞 Settings...</h1>;
}

function Profile() {
    return <h1>📞 Profile...</h1>;
}

// 2. Главный компонент App
function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Layout />}>
                    <Route index element={<Home />} />
                    <Route path="about" element={<About />} />
                    <Route path="contact" element={<Contact />} />
                    <Route path="dashboard" element={<Dashboard />}>
                        <Route index element={<DashboardHome />} />{" "}
                        <Route path="settings" element={<Settings />} />{" "}
                        <Route path="profile" element={<Profile />} />{" "}
                    </Route>
                </Route>
                <Route path="*" element={ <h1>Not Found</h1> } />
            </Routes>
        </BrowserRouter>
    );
}

export default App;
```

> ```Dashboard.js```

```js
// components/Dashboard.js
import { Outlet, Link } from "react-router-dom";

function Dashboard() {
    return (
        <div className="dashboard">
            <nav>
                <Link to="settings">Настройки</Link>
                <Link to="profile">Профиль</Link>
            </nav>
            <main>
                <Outlet /> {/* ← Сюда вставятся Settings или Profile */}
            </main>
        </div>
    );
}

export default Dashboard; 
```

> ```Layout```

```js
// components/Layout.js
import { Outlet, Link } from "react-router-dom";

function Layout() {
    return (
        <div className="layout">
          
            <header>
                <h1>Мой Сайт</h1>
                <nav>
                    <Link to="/">Главная</Link>
                    <Link to="about">О нас</Link> 
					<Link to="contact">Контакты</Link>
					<Link to="dashboard">Dashboard</Link>
                </nav>
            </header>

          
            <main>
                <Outlet />
            </main>

            
            <footer>© 2024 Все права защищены</footer>
        </div>
    );
}

export default Layout;
```
