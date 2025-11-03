# React.js Basics - Interview Questions

## What is React?

React is a JavaScript library for building user interfaces, developed by Facebook. It's component-based, declarative, and uses a virtual DOM for efficient rendering.

## What are the main features of React?

- **Virtual DOM**: Efficient DOM manipulation
- **Component-Based**: Reusable UI components
- **Unidirectional Data Flow**: Data flows from parent to child
- **JSX**: JavaScript XML syntax
- **Declarative**: Describe what UI should look like

## What is JSX?

JSX is a syntax extension for JavaScript that looks similar to HTML. It allows you to write HTML-like code in JavaScript files.

```jsx
const element = <h1>Hello, World!</h1>;
```

## What is the difference between Element and Component?

- **Element**: Plain object describing what you want to see on screen
- **Component**: Function or class that returns elements

```jsx
// Element
const element = <div>Hello</div>;

// Component
const Component = () => <div>Hello</div>;
```

## What are Components in React?

Components are independent, reusable pieces of UI. They accept inputs (props) and return React elements.

## Functional vs Class Components?

**Functional Component:**

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

**Class Component:**

```jsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

## What are Props?

Props (properties) are read-only inputs passed from parent to child components.

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

<Welcome name="Sara" />;
```

## What is State?

State is a built-in object that stores component data that can change over time.

```jsx
const [count, setCount] = useState(0);
```

## Props vs State?

- **Props**: Passed from parent, immutable in child
- **State**: Managed within component, mutable

## What is the Virtual DOM?

A lightweight copy of the actual DOM. React uses it to:

1. Compare with previous version (diffing)
2. Calculate minimal changes needed
3. Update only changed parts in real DOM

## Why use React instead of vanilla JavaScript?

- Component reusability
- Efficient updates with Virtual DOM
- Large ecosystem and community
- Better code organization
- Easier to maintain and test
