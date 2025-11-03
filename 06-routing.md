# React Router - Interview Questions

## What is React Router?
Library for handling routing in React applications.

## Installation
```bash
npm install react-router-dom
```

## Basic Setup
```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

## Route Parameters
```jsx
<Route path="/user/:id" element={<User />} />

function User() {
  const { id } = useParams();
  return <div>User ID: {id}</div>;
}
```

## Nested Routes
```jsx
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="profile" element={<Profile />} />
  <Route path="settings" element={<Settings />} />
</Route>

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Outlet /> {/* Renders child routes */}
    </div>
  );
}
```

## Navigation Hooks
```jsx
import { useNavigate, useLocation } from 'react-router-dom';

function MyComponent() {
  const navigate = useNavigate();
  const location = useLocation();
  
  const goToHome = () => navigate('/');
  const goBack = () => navigate(-1);
  
  return <div>Current path: {location.pathname}</div>;
}
```

## Protected Routes
```jsx
function ProtectedRoute({ children }) {
  const isAuthenticated = useAuth();
  return isAuthenticated ? children : <Navigate to="/login" />;
}

<Route path="/dashboard" element={
  <ProtectedRoute>
    <Dashboard />
  </ProtectedRoute>
} />
```
