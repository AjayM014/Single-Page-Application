# Single-Page-Application

## Develop a Single Page Application(SPA) Using React Router 
Reg No: 212223040009

### PROGRAM
```
import React from 'react'
import {
  BrowserRouter as Router,
  Routes,
  Route,
  Link,
  Navigate,
  useLocation,
  useNavigate,
  Outlet
} from 'react-router-dom'

// Simple demo auth using localStorage
const AUTH_KEY = 'demo_auth_true'
const Auth = {
  signin(cb) {
    localStorage.setItem(AUTH_KEY, '1')
    setTimeout(cb, 100) // simulate async
  },
  signout(cb) {
    localStorage.removeItem(AUTH_KEY)
    setTimeout(cb, 100)
  },
  isAuthenticated() {
    return localStorage.getItem(AUTH_KEY) === '1'
  }
}

// Protects nested dashboard routes
function ProtectedRoute({ children }) {
  const location = useLocation()
  if (!Auth.isAuthenticated()) {
    // Redirect to login and keep the attempted location
    return <Navigate to="/login" replace state={{ from: location }} />
  }
  return children
}

export default function App() {
  return (
    <Router>
      <div className="app-shell">
        <header className="nav">
          <Link to="/">Home</Link>
          <Link to="/dashboard">Dashboard</Link>
          <Link to="/login">Login</Link>
        </header>

        <main className="card">
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/login" element={<Login />} />

            <Route path="/dashboard" element={
              <ProtectedRoute>
                <DashboardLayout />
              </ProtectedRoute>
            }>
              <Route index element={<Navigate to="profile" replace />} />
              <Route path="profile" element={<Profile />} />
              <Route path="settings" element={<Settings />} />
              <Route path="notifications" element={<Notifications />} />
            </Route>

            <Route path="*" element={<NoMatch />} />
          </Routes>
        </main>
      </div>
    </Router>
  )
}

/* --- Pages & components --- */

function Home() {
  return (
    <section>
      <h1 className="title">Home Page</h1>
      <p><Link to="/login" className="link">Go to Login</Link></p>
    </section>
  )
}

function Login() {
  const navigate = useNavigate()
  const location = useLocation()
  const from = location.state?.from?.pathname || '/dashboard'

  function handleLogin() {
    Auth.signin(() => {
      navigate(from, { replace: true })
    })
  }

  return (
    <section>
      <h1 className="title">Login Page</h1>
      <button onClick={handleLogin} className="btn">Login</button>
    </section>
  )
}

function DashboardLayout() {
  const navigate = useNavigate()

  function handleSignout() {
    Auth.signout(() => navigate('/', { replace: true }))
  }

  return (
    <section>
      <h1 className="title">Dashboard</h1>

      <nav className="subnav">
        <Link to="profile" className="link">Profile</Link>
        <span className="sep">|</span>
        <Link to="settings" className="link">Settings</Link>
        <span className="sep">|</span>
        <Link to="notifications" className="link">Notifications</Link>
      </nav>

      <div style={{ marginTop: 12 }}>
        <button onClick={handleSignout} className="btn btn-ghost">Sign out</button>
      </div>

      <div className="outlet">
        <Outlet />
      </div>
    </section>
  )
}

function Profile() {
  return (
    <div style={{ marginTop: 18 }}>
      <h2 className="section-title">Profile</h2>
      <p>This is your profile page.</p>
    </div>
  )
}

function Settings() {
  return (
    <div style={{ marginTop: 18 }}>
      <h2 className="section-title">Settings</h2>
      <p>Adjust your preferences here.</p>
    </div>
  )
}

function Notifications() {
  return (
    <div style={{ marginTop: 18 }}>
      <h2 className="section-title">Notifications</h2>
      <p>Recent notifications appear here.</p>
    </div>
  )
}

function NoMatch() {
  return (
    <div>
      <h1 className="title">404 — Not Found</h1>
      <p>The page you're looking for doesn't exist.</p>
    </div>
  )
}

```

## OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/22377e1a-cde9-4126-bb3d-f903014b0966" />
<img width="1920" height="1080" alt="Screenshot 2025-11-18 114014" src="https://github.com/user-attachments/assets/74d97c58-1ffa-4018-a100-ea22f482f820" />


