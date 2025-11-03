# React Lifecycle - Interview Questions

## What are Lifecycle Methods?
Methods that get called at different stages of a component's existence.

## Class Component Lifecycle Phases
1. **Mounting**: Component is being created and inserted into DOM
2. **Updating**: Component is being re-rendered
3. **Unmounting**: Component is being removed from DOM
4. **Error Handling**: Error occurred during rendering

## Mounting Phase Methods

### constructor()
```jsx
constructor(props) {
  super(props);
  this.state = { count: 0 };
}
```

### static getDerivedStateFromProps()
```jsx
static getDerivedStateFromProps(props, state) {
  if (props.value !== state.value) {
    return { value: props.value };
  }
  return null;
}
```

### render()
```jsx
render() {
  return <div>{this.state.count}</div>;
}
```

### componentDidMount()
```jsx
componentDidMount() {
  // Called after component is mounted
  // Good for: API calls, subscriptions, timers
  fetch('/api/data')
    .then(res => res.json())
    .then(data => this.setState({ data }));
}
```

## Updating Phase Methods

### shouldComponentUpdate()
```jsx
shouldComponentUpdate(nextProps, nextState) {
  // Return false to prevent re-render
  return nextState.count !== this.state.count;
}
```

### getSnapshotBeforeUpdate()
```jsx
getSnapshotBeforeUpdate(prevProps, prevState) {
  // Capture info before DOM updates
  return { scrollPosition: window.scrollY };
}
```

### componentDidUpdate()
```jsx
componentDidUpdate(prevProps, prevState, snapshot) {
  // Called after component updates
  if (prevProps.userId !== this.props.userId) {
    this.fetchUser(this.props.userId);
  }
}
```

## Unmounting Phase

### componentWillUnmount()
```jsx
componentWillUnmount() {
  // Cleanup: remove listeners, cancel timers, abort requests
  clearInterval(this.timer);
  this.subscription.unsubscribe();
}
```

## Error Handling Methods

### static getDerivedStateFromError()
```jsx
static getDerivedStateFromError(error) {
  return { hasError: true };
}
```

### componentDidCatch()
```jsx
componentDidCatch(error, errorInfo) {
  // Log error to service
  logErrorToService(error, errorInfo);
}
```

## Lifecycle in Functional Components (Hooks)

### componentDidMount equivalent
```jsx
useEffect(() => {
  // Runs once on mount
}, []);
```

### componentDidUpdate equivalent
```jsx
useEffect(() => {
  // Runs on every update
});

useEffect(() => {
  // Runs when dependencies change
}, [dep1, dep2]);
```

### componentWillUnmount equivalent
```jsx
useEffect(() => {
  return () => {
    // Cleanup function
  };
}, []);
```

### Complete lifecycle example
```jsx
useEffect(() => {
  // componentDidMount
  const subscription = subscribe();
  
  return () => {
    // componentWillUnmount
    subscription.unsubscribe();
  };
}, []); // Empty array = mount/unmount only
```

## Lifecycle Order
**Mounting:**
1. constructor
2. getDerivedStateFromProps
3. render
4. componentDidMount

**Updating:**
1. getDerivedStateFromProps
2. shouldComponentUpdate
3. render
4. getSnapshotBeforeUpdate
5. componentDidUpdate

**Unmounting:**
1. componentWillUnmount

## Deprecated Lifecycle Methods (Don't use)
- componentWillMount
- componentWillReceiveProps
- componentWillUpdate

## When to use each lifecycle method?
- **componentDidMount**: API calls, subscriptions, DOM manipulation
- **componentDidUpdate**: Respond to prop/state changes, conditional API calls
- **componentWillUnmount**: Cleanup (timers, subscriptions, listeners)
- **shouldComponentUpdate**: Performance optimization
- **getDerivedStateFromProps**: Sync state with props (rare use case)
