> ```index.css```

```js
/* Used by default with NavLink */ 
.active{
  color: yellow; 
  text-decoration: none;
}  

/* ClassName */ 
/* className={({ isActive }) => isActive ? 'activeLink' : 'inActiveLink'  }  */ 
.activeLink{
  color: yellow; 
  text-decoration: none;
}
```



> ```App.js```

```js

import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./Layout";
import Dashboard from "./Dashboard";
import './App.css'
import "./index.css";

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

> ```Menu```

```js
import {  NavLink, Link} from "react-router-dom";

const Menu = () => {
	return (
		<>
        <nav>
            <NavLink to="/">Главная</NavLink>
            <NavLink
                className={({ isActive }) =>
                    isActive ? "activeLink" : "inActiveLink"
                }
                to="about"
            >
                О нас
            </NavLink>
            <NavLink
                style={({ isActive }) =>
                    isActive ? { color: "lightyellow" } : {}
                }
                to="contact"
            >
                Контакты
            </NavLink>
            <Link to="dashboard">Dashboard</Link>
        </nav>
    </>
	)
};

export default Menu;
```

> ```Layout```

```js
import { Outlet } from "react-router-dom";
import Menu from './components/Menu.jsx';

function Layout() {
    return (
        <div className="layout">
            <header>
                <h1>Мой Сайт</h1>
                 <Menu/>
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

> ```Link```

```js
import {Link} from 'react-router-dom'
...
<Link to={`/blogs/${post.id}`}>
     <h2>{post.title}</h2>
     <p>{post.author}</p>
</Link>
```

> ```useParams```

```js
 ...
<Route path="/blogs/:id" element={<BlogDetail />} />
...
import { useParams } from 'react-router-dom'

const BlogDetail = () => {
    const { id } = useParams();

return (
    <div className="blog-details">
       <h2>Blog Details - {id}</h2>
    </div>
```
