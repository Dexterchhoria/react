# Advanced React Concepts - Interview Questions

## What is Context API?
Provides a way to pass data through component tree without prop drilling.

```jsx
// Create Context
const ThemeContext = React.createContext('light');

// Provider
function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

// Consumer (Class)
class ThemedButton extends React.Component {
  static contextType = ThemeContext;
  render() {
    return <button theme={this.context}>Button</button>;
  }
}

// Consumer (Functional)
function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button theme={theme}>Button</button>;
}
```

## What are Higher-Order Components (HOC)?
Function that takes a component and returns a new enhanced component.

```jsx
function withLoading(Component) {
  return function WithLoadingComponent({ isLoading, ...props }) {
    if (isLoading) return <div>Loading...</div>;
    return <Component {...props} />;
  };
}

const EnhancedComponent = withLoading(MyComponent);
```

## What are Render Props?
Technique for sharing code using a prop whose value is a function.

```jsx
class Mouse extends React.Component {
  state = { x: 0, y: 0 };

  handleMouseMove = (event) => {
    this.setState({ x: event.clientX, y: event.clientY });
  };

  render() {
    return (
      <div onMouseMove={this.handleMouseMove}>
        {this.props.render(this.state)}
      </div>
    );
  }
}

// Usage
<Mouse render={({ x, y }) => (
  <h1>Position: {x}, {y}</h1>
)} />
```

## What is Code Splitting?
Splitting code into smaller bundles loaded on demand.

```jsx
// Dynamic import
const OtherComponent = React.lazy(() => import('./OtherComponent'));

function MyComponent() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <OtherComponent />
    </Suspense>
  );
}
```

## What is React.memo()?
Higher-order component that memoizes functional components.

```jsx
const MyComponent = React.memo(function MyComponent(props) {
  return <div>{props.name}</div>;
});

// With custom comparison
const MyComponent = React.memo(
  function MyComponent(props) {
    return <div>{props.name}</div>;
  },
  (prevProps, nextProps) => {
    return prevProps.name === nextProps.name;
  }
);
```

## What are Portals?
Render children into a DOM node outside parent component hierarchy.

```jsx
ReactDOM.createPortal(
  child,
  document.getElementById('modal-root')
);

// Example
function Modal({ children }) {
  return ReactDOM.createPortal(
    <div className="modal">{children}</div>,
    document.getElementById('modal-root')
  );
}
```

## What are Error Boundaries?
Components that catch JavaScript errors in child component tree.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

## What are Fragments?
Group multiple elements without adding extra DOM nodes.

```jsx
// Long syntax
<React.Fragment>
  <ChildA />
  <ChildB />
</React.Fragment>

// Short syntax
<>
  <ChildA />
  <ChildB />
</>

// With key
<React.Fragment key={item.id}>
  <dt>{item.term}</dt>
  <dd>{item.description}</dd>
</React.Fragment>
```

## What are Refs and when to use them?
Direct access to DOM elements or component instances.

```jsx
const inputRef = useRef(null);

function handleClick() {
  inputRef.current.focus();
}

return <input ref={inputRef} />;
```

**Use cases:**
- Managing focus, text selection
- Triggering animations
- Integrating with third-party DOM libraries

## What is forwardRef()?
Passes ref through component to child.

```jsx
const FancyButton = React.forwardRef((props, ref) => (
  <button ref={ref} className="fancy-button">
    {props.children}
  </button>
));

// Usage
const ref = useRef();
<FancyButton ref={ref}>Click me!</FancyButton>
```

## What is Strict Mode?
Development mode tool for highlighting potential problems.

```jsx
<React.StrictMode>
  <App />
</React.StrictMode>
```

**Checks for:**
- Unsafe lifecycle methods
- Legacy string ref API
- Deprecated findDOMNode
- Unexpected side effects
- Legacy context API

## What is Suspense?
Component for handling async operations (code splitting, data fetching).

```jsx
<Suspense fallback={<Loading />}>
  <LazyComponent />
</Suspense>
```

## What are Controlled vs Uncontrolled Components?

**Controlled:**
```jsx
const [value, setValue] = useState('');
<input value={value} onChange={e => setValue(e.target.value)} />
```

**Uncontrolled:**
```jsx
const inputRef = useRef();
<input ref={inputRef} defaultValue="initial" />
// Access via inputRef.current.value
```

## What is Reconciliation?
Process of comparing Virtual DOM with previous version to determine minimal changes needed.

## What is the Diffing Algorithm?
Algorithm React uses to diff two trees:
1. Different element types → rebuild tree
2. Same element type → update attributes
3. Component elements → update props
4. Keys → identify which items changed

## What are Keys and why are they important?
Help React identify which items changed, added, or removed.

```jsx
// Good
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

// Bad (index as key)
{items.map((item, index) => (
  <li key={index}>{item.name}</li>
))}
```
