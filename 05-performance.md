# React Performance Optimization - Interview Questions

## How to optimize React performance?

### 1. Use React.memo()
Prevents unnecessary re-renders of functional components.

```jsx
const ExpensiveComponent = React.memo(({ data }) => {
  return <div>{data}</div>;
});
```

### 2. Use useMemo()
Memoize expensive computations.

```jsx
const expensiveValue = useMemo(() => {
  return computeExpensiveValue(a, b);
}, [a, b]);
```

### 3. Use useCallback()
Memoize callback functions.

```jsx
const handleClick = useCallback(() => {
  doSomething(value);
}, [value]);
```

### 4. Code Splitting
Split code into smaller chunks.

```jsx
const LazyComponent = React.lazy(() => import('./LazyComponent'));

<Suspense fallback={<Loading />}>
  <LazyComponent />
</Suspense>
```

### 5. Virtualization
Render only visible items in long lists.

```jsx
import { FixedSizeList } from 'react-window';

<FixedSizeList
  height={500}
  itemCount={1000}
  itemSize={35}
>
  {Row}
</FixedSizeList>
```

### 6. Avoid Inline Functions
```jsx
// Bad
<button onClick={() => handleClick(id)}>Click</button>

// Good
const onClick = useCallback(() => handleClick(id), [id]);
<button onClick={onClick}>Click</button>
```

### 7. Avoid Inline Objects/Arrays
```jsx
// Bad
<Component style={{ margin: 10 }} />

// Good
const style = { margin: 10 };
<Component style={style} />
```

### 8. Use Production Build
```bash
npm run build
```

### 9. Lazy Load Images
```jsx
<img loading="lazy" src="image.jpg" alt="description" />
```

### 10. Debounce/Throttle Event Handlers
```jsx
import { debounce } from 'lodash';

const handleSearch = debounce((value) => {
  search(value);
}, 300);
```

## What is React.PureComponent?
Class component that implements shouldComponentUpdate with shallow prop/state comparison.

```jsx
class MyComponent extends React.PureComponent {
  render() {
    return <div>{this.props.name}</div>;
  }
}
```

## When to use useMemo vs useCallback?
- **useMemo**: Memoize computed values
- **useCallback**: Memoize functions

```jsx
// useMemo - returns value
const sortedList = useMemo(() => list.sort(), [list]);

// useCallback - returns function
const handleSort = useCallback(() => list.sort(), [list]);
```

## What is the difference between React.memo and useMemo?
- **React.memo**: Memoizes entire component
- **useMemo**: Memoizes value within component

## How to prevent unnecessary re-renders?
1. Use React.memo for functional components
2. Use PureComponent for class components
3. Implement shouldComponentUpdate
4. Use useCallback for functions
5. Use useMemo for computed values
6. Proper key usage in lists
7. Avoid creating new objects/arrays in render

## What is shouldComponentUpdate?
Lifecycle method to control re-rendering.

```jsx
shouldComponentUpdate(nextProps, nextState) {
  return nextProps.value !== this.props.value;
}
```

## What are the performance issues with Context?
All consumers re-render when context value changes. Solutions:
1. Split contexts
2. Memoize context value
3. Use multiple contexts

```jsx
// Memoize context value
const value = useMemo(() => ({ user, theme }), [user, theme]);
<MyContext.Provider value={value}>
```

## How to measure React performance?

### React DevTools Profiler
```jsx
<Profiler id="App" onRender={callback}>
  <App />
</Profiler>
```

### Chrome DevTools Performance Tab
Record and analyze component render times.

### Why Did You Render
Library to track unnecessary re-renders.

```jsx
import whyDidYouRender from '@welldone-software/why-did-you-render';
whyDidYouRender(React);
```

## What is Windowing/Virtualization?
Technique to render only visible items in large lists.

Libraries:
- react-window
- react-virtualized

```jsx
import { FixedSizeList } from 'react-window';

const Row = ({ index, style }) => (
  <div style={style}>Row {index}</div>
);

<FixedSizeList
  height={150}
  itemCount={1000}
  itemSize={35}
  width={300}
>
  {Row}
</FixedSizeList>
```

## What is Bundle Size Optimization?
- Tree shaking
- Code splitting
- Dynamic imports
- Remove unused dependencies
- Use production builds
- Compress assets

## What is the React Profiler API?
Measures rendering performance programmatically.

```jsx
function onRenderCallback(
  id, // component id
  phase, // "mount" or "update"
  actualDuration, // time spent rendering
  baseDuration, // estimated time without memoization
  startTime, // when React began rendering
  commitTime, // when React committed update
  interactions // Set of interactions
) {
  console.log(`${id} took ${actualDuration}ms`);
}

<Profiler id="Navigation" onRender={onRenderCallback}>
  <Navigation />
</Profiler>
```

## What are Web Workers in React?
Run JavaScript in background threads for heavy computations.

```jsx
// worker.js
self.addEventListener('message', (e) => {
  const result = heavyComputation(e.data);
  self.postMessage(result);
});

// Component
const worker = new Worker('worker.js');
worker.postMessage(data);
worker.onmessage = (e) => {
  setResult(e.data);
};
```

## What is Concurrent Mode?
Experimental feature for better UX with interruptible rendering.

```jsx
import { createRoot } from 'react-dom/client';

const root = createRoot(document.getElementById('root'));
root.render(<App />);
```

## What are Transitions?
Mark updates as non-urgent.

```jsx
import { useTransition } from 'react';

const [isPending, startTransition] = useTransition();

startTransition(() => {
  setSearchQuery(input);
});
```
