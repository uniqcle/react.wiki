### useEffect основы и зависимости

```js
// при каждом рендере компонента. 
// 1й запуск + изменении стейта.
useEffect(() => {
        console.log('useEffect')
    })
```
```js
// только при 1м рендере компонента.
useEffect(() => {
        console.log('useEffect')
    }, [])
```
```js
// при 1м рендере компонента и 
// при изменении ТОЛЬКО стейта posts
useEffect(() => {
        console.log('useEffect')
    }, [posts])
```


```js
const Main = () => {

    const [posts, setPosts] = useState([
        {
            title: "My First Blog",
            body: "Lorem ipsum dolor sit amet consectetur ?",
            author: "John Doe",
            id: 1
        },
        ...
    ]);

    // useEffect выполняется при рендере. Передаются с зависимостями
    // [], [posts]
    useEffect(() => {
        console.log('useEffect')
    }, [posts])

    const deleteItem = (id) => {
        const filteredPosts = posts.filter(post => {
            return post.id !== id
        })

        setPosts(filteredPosts)
    }


    return (
    ...
```

### Очистка side эффектов запущенных в useEffect

```js
// useEffect сработает при первом рендере компонента
useEffect(() => {
    window.addEventListener('resize', changeWidth);

    // возвращает ф-ию, когда компонент будет размонтирован
    // т.е в момент удаления компонента со страницы, она будет запущена
    return () => {
        window.removeEventListener('resize', changeWidth)
    }
}, []);
```

<details>
<summary>Очистка side эффектов</summary>

```js
import { useState, useEffect } from 'react'

const UseEffect = () => {

    const [windowWidth, setWindowWidth] = useState(0);

    const changeWidth = () => {
        setWindowWidth(window.innerWidth)
    }

useEffect(() => {
    window.addEventListener('resize', changeWidth);

    // возвращает ф-ию, когда компонент будет размонтирован
    // т.е в момент удаления компонента со страницы, она будет запущена
    return () => {
        console.log('remove resize listener')
        window.removeEventListener('resize', changeWidth)
    }
}, []);

    return (<>

        <div className="container">
            <h2>useEffect</h2>
            <p>{windowWidth}</p>
        </div>


    </>);
}

export default UseEffect;
```

</details>

### fetch запросы внутри useEffect

```js
const [todoTitle, setTodoTitle] = useState('')

useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/todos/2')
        .then((response) => {
            return response.json()
        })
        .then((data) => {
            setTodoTitle(data.title)
        })
}, []);
```

<details>
<summary>Пример кода</summary>

```js
import { useEffect, useState } from 'react'
import BlogList from './BlogList'

const Main = () => {

    const [posts, setPosts] = useState(null);
    const [isLoading, setLoading] = useState(true);
    const [error, setError] = useState(null)

    useEffect(() => {

        fetch(' http://localhost:8000/posts').then(
            res => {

                if (res.ok !== true) {
                    throw Error('Данные не загружены')
                }

                return res.json()

            }).then(data => {

                setPosts(data)
                setLoading(false)
                setError(null)

            }).catch((err) => {

                setError(err.message)
                setLoading(false)
            })

    }, [])


    return (

        <div className="blogList">
            {error && <div>{error}</div>}
            {isLoading && <div>Loading...</div>}

            {posts && <BlogList posts={posts} />}
        </div>


    );
}

export default Main;
```

</details>