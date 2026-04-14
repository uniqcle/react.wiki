> ```main.js```

```js
import { useEffect, useState } from 'react'
import BlogList from './BlogList'
import useFetch from '../useFetch';

const Main = () => {

    const { data, isLoading, error } = useFetch(' http://localhost:8000/posts')

    return (

        <div className="blogList">
            {error && <div>{error}</div>}
            {isLoading && <div>Loading...</div>}

            {data && <BlogList posts={data} />}
        </div>


    );
}

export default Main;
```

> ```useFetch.js```

```js
import { useState, useEffect } from 'react'

const useFetch = (url) => {

    const [data, setData] = useState(null);
    const [isLoading, setLoading] = useState(true);
    const [error, setError] = useState(null)

    useEffect(() => {

        fetch(url).then(
            res => {

                if (res.ok !== true) {
                    throw Error('Данные не загружены')
                }

                return res.json()

            }).then(data => {

                setData(data)
                setLoading(false)
                setError(null)

            }).catch((err) => {

                setError(err.message)
                setLoading(false)
            })

    }, [])

    return {data, isLoading, error}
}

export default useFetch; 
```
