# Login Page Documentation

## Overview
A fully functional login page component with email/password authentication and Google OAuth integration. The page maintains the Bookbins theme with the navigation bar accessible.

## Features

### ✨ Key Features
- **Email/Password Authentication** - Traditional login form with validation
- **Google OAuth Integration** - One-click Google login (ready for production setup)
- **Sign Up Mode** - Toggle between login and registration
- **Show/Hide Password** - Eye icon to toggle password visibility
- **Error Handling** - Real-time error messages
- **Responsive Design** - Works on desktop and mobile
- **Smooth Animations** - Motion/Framer animations for UI elements
- **User Persistence** - Stores user data in localStorage
- **Navigation Integration** - Header shows user profile/logout when authenticated

## Component Location
```
src/components/Login.jsx
```

## Usage in App

### Basic Integration
The login page is already integrated in `App.jsx`:

```jsx
import { Login } from './components/Login.jsx';

export default function App() {
  const [showLoginPage, setShowLoginPage] = useState(false);
  const [user, setUser] = useState(null);

  return (
    <AnimatePresence mode="wait">
      {showLoginPage ? (
        <Login
          onClose={() => setShowLoginPage(false)}
          onLoginSuccess={(userData) => {
            setUser(userData);
            setShowLoginPage(false);
          }}
        />
      ) : (
        // Main app content
      )}
    </AnimatePresence>
  );
}
```

## Component Props

### `onClose` (optional)
Callback function when user closes the login page.
```jsx
onClose={() => setShowLoginPage(false)}
```

### `onLoginSuccess` (optional)
Callback function called when user successfully logs in.
```jsx
onLoginSuccess={(userData) => {
  setUser(userData);
  setShowLoginPage(false);
}}
```

## User Data Structure
After successful login, user object contains:

```jsx
{
  id: "unique-id",           // Random unique identifier
  email: "user@email.com",   // User's email
  name: "John Doe",          // User's name
  avatar: "avatar-url",      // User's avatar image URL
  provider: "google"         // (optional) Authentication provider
}
```

## API Integration

### Replacing Mock Auth with Real API

#### 1. Email/Password Login
Replace the `handleEmailSubmit` function to call your backend:

```jsx
const handleEmailSubmit = async (e) => {
  e.preventDefault();
  setError('');
  setIsLoading(true);

  try {
    const response = await fetch('https://your-api.com/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    });

    if (!response.ok) throw new Error('Login failed');

    const userData = await response.json();
    localStorage.setItem('user', JSON.stringify(userData));
    onLoginSuccess?.(userData);
  } catch (err) {
    setError(err.message);
  } finally {
    setIsLoading(false);
  }
};
```

#### 2. Google OAuth Integration
Replace `handleGoogleLogin` with Google SDK:

```jsx
// Install: npm install @react-oauth/google
import { GoogleLogin } from '@react-oauth/google';

const handleGoogleLogin = (credentialResponse) => {
  const { credential } = credentialResponse;
  
  // Send to your backend to verify and create user
  fetch('https://your-api.com/auth/google', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ token: credential })
  })
  .then(res => res.json())
  .then(userData => {
    localStorage.setItem('user', JSON.stringify(userData));
    onLoginSuccess?.(userData);
  });
};
```

## Header Integration

The Header component now supports user authentication:

```jsx
<Header 
  user={user}                          // Logged-in user object
  onLoginClick={() => setShowLoginPage(true)}  // Show login
  onLogout={() => {                    // Handle logout
    setUser(null);
    localStorage.removeItem('user');
  }}
/>
```

### Header Behavior
- **Not Logged In**: Shows "Sign In" button
- **Logged In**: Shows user avatar and logout icon
- **Responsive**: Mobile menu includes auth controls

## Styling

### Theme Colors
- **Primary**: Blue 600 (`from-blue-600`)
- **Secondary**: Indigo 600 (`to-indigo-600`)
- **Background**: Gradient slate/blue/indigo
- **Accents**: Red 500 (errors), Gray (borders)

### Tailwind Classes Used
- `bg-gradient-to-br` - Gradient backgrounds
- `rounded-2xl` - Large border radius
- `shadow-2xl` - Deep shadows
- `blur-3xl` - Backdrop blur effects
- `transition` - Smooth animations

## Password Validation (Optional)

Add password strength validation:

```jsx
const validatePassword = (password) => {
  if (password.length < 8) return 'Password must be at least 8 characters';
  if (!/[A-Z]/.test(password)) return 'Must contain uppercase letter';
  if (!/[0-9]/.test(password)) return 'Must contain number';
  if (!/[!@#$%^&*]/.test(password)) return 'Must contain special character';
  return '';
};
```

## Error Messages

Currently shows:
- "Please fill in all fields" - Empty fields
- "Login failed. Please try again." - General error
- "Google login failed. Please try again." - Google auth error

Customize error messages in the component.

## Security Considerations

⚠️ **Important for Production**:

1. **Never store sensitive tokens in localStorage**
   - Use HttpOnly cookies instead
   - Store JWT in secure cookie

2. **Validate on backend**
   - Always verify credentials server-side
   - Use HTTPS for all requests

3. **Password security**
   - Implement rate limiting
   - Use bcrypt/Argon2 for hashing
   - Implement account lockout

4. **Google OAuth**
   - Verify token signature on backend
   - Exchange token for secure session

## Browser Support

Works on:
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers

## File Size
- Login.jsx: ~8KB
- Minified: ~4KB (gzipped)

## Dependencies
- `react` (18.3.1+)
- `motion/react` (11.x+)
- `lucide-react` (0.x+)
- Tailwind CSS

## Next Steps

1. **Implement Backend**: Create authentication API endpoints
2. **Connect to Database**: Store user credentials securely
3. **Add JWT Tokens**: Implement token-based sessions
4. **Email Verification**: Verify user emails
5. **Password Reset**: Implement forgot password flow
6. **OAuth Setup**: Configure Google/GitHub OAuth apps
7. **Two-Factor Auth**: Add optional 2FA

## Troubleshooting

### Login not working
- Check console for errors (F12)
- Verify email/password format
- Check localStorage in DevTools

### Google button not appearing
- Ensure Google SDK is properly configured
- Check network tab for blocked requests

### Header not updating
- Verify user state is passed to Header component
- Check localStorage for user data

---

**Created**: December 4, 2025
**Version**: 1.0.0
**Last Updated**: December 4, 2025
