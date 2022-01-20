### React Transition Group

```https://reactcommunity.org/react-transition-group/```

```js
import { CSSTransition, TransitionGroup } from 'react-transition-group';
...
<TransitionGroup>
    {posts.map((post, index) => (
        <CSSTransition key={post.id} timeout={500} classNames="post">
            <PostItem remove={remove} number={index + 1} post={post} />
        </CSSTransition>
    ))}
</TransitionGroup>
```
```css
.post-enter {
  opacity: 0;
}
.post-enter-active {
  opacity: 1;
  transition: opacity 500ms ease-in;
}
.post-exit {
  opacity: 1;
}
.post-exit-active {
  opacity: 0;
  transition: opacity 500ms ease-in;
}
```