# React Hooks - Interview Questions

## What are Hooks?
Hooks are functions that let you use state and other React features in functional components.

## Rules of Hooks
1. Only call hooks at the top level (not in loops, conditions, or nested functions)
2. Only call hooks from React functions (components or custom hooks)

## useState Hook
Manages state in functional components.

```jsx
const [state, setState] = useState(initialValue);

// Example
const [count, setCount] = useState(0);
const increment = () => setCount(count + 1);
const incrementPrev = () => setCount(prev => prev + 1); // Better
```

## useEffect Hook
Performs side effects in functional components (data fetching, subscriptions, DOM manipulation).

```jsx
useEffect(() => {
  // Effect code
  return () => {
    // Cleanup code
  };
}, [dependencies]);

// Examples
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]); // Runs when count changes

useEffect(() => {
  fetchData();
}, []); // Runs once on mount

useEffect(() => {
  const timer = setInterval(() => {}, 1000);
  return () => clearInterval(timer); // Cleanup
}, []);
```

## useContext Hook
Accesses context values without prop drilling.

```jsx
const ThemeContext = React.createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div>Theme: {theme}</div>;
}
```

## useReducer Hook
Alternative to useState for complex state logic.

```jsx
const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
    </>
  );
}
```

## useCallback Hook
Memoizes callback functions to prevent unnecessary re-renders.

```jsx
const memoizedCallback = useCallback(() => {
  doSomething(a, b);
}, [a, b]);

// Example
const handleClick = useCallback(() => {
  console.log(count);
}, [count]);
```

## useMemo Hook
Memoizes expensive computations.

```jsx
const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);

// Example
const expensiveResult = useMemo(() => {
  return items.filter(item => item.price > 100);
}, [items]);
```

## useRef Hook
Creates a mutable reference that persists across renders.

```jsx
const ref = useRef(initialValue);

// DOM reference
const inputRef = useRef(null);
<input ref={inputRef} />
inputRef.current.focus();

// Storing mutable value
const countRef = useRef(0);
countRef.current += 1;
```

## useLayoutEffect Hook
Similar to useEffect but fires synchronously after DOM mutations.

```jsx
useLayoutEffect(() => {
  // Measure DOM before browser paints
}, []);
```

## useImperativeHandle Hook
Customizes the instance value exposed to parent components when using ref.

```jsx
const FancyInput = forwardRef((props, ref) => {
  const inputRef = useRef();
  useImperativeHandle(ref, () => ({
    focus: () => {
      inputRef.current.focus();
    }
  }));
  return <input ref={inputRef} />;
});
```

## Custom Hooks
Reusable functions that use React hooks.

```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      });
  }, [url]);

  return { data, loading };
}

// Usage
const { data, loading } = useFetch('/api/users');
```

## When to use useCallback vs useMemo?
- **useCallback**: Memoize functions (returns the function itself)
- **useMemo**: Memoize values (returns the result of the function)

## Difference between useEffect and useLayoutEffect?
- **useEffect**: Runs asynchronously after paint
- **useLayoutEffect**: Runs synchronously before paint (use for DOM measurements)
