```
npm i prop-types@15.6.2
```

```js
import PropTypes from 'prop-types';
...
Pagination.propTypes = {
    itemsCount: PropTypes.number.isRequired,
    pageSize: PropTypes.number.isRequired,
    currentPage: PropTypes.number.isRequired,
    onPageChange: PropTypes.func.isRequired
}

export default Pagination;
```
```https://www.npmjs.com/package/prop-types```

```https://ru.reactjs.org/docs/typechecking-with-proptypes.html```