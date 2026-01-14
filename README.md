# 🔐 Laravel Sanctum Secure Backend System

Complete guide to building a secure authentication system using Laravel 12 with Sanctum for React/SPA applications.

## 📋 Table of Contents

- [Features](#features)
- [Security Highlights](#security-highlights)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Database Setup](#database-setup)
- [API Endpoints](#api-endpoints)
- [Frontend Integration](#frontend-integration)
- [Testing](#testing)
- [Production Deployment](#production-deployment)
- [Troubleshooting](#troubleshooting)

---

## ✨ Features

- 🔒 HTTP-only cookie-based authentication
- 👥 Role-based access control (Admin, Editor, Student)
- 🛡️ CSRF protection
- 🔐 Session-based auth with Laravel Sanctum
- 🚫 XSS attack prevention
- ⚡ Fast and secure
- 🎯 SPA-friendly (React, Vue, Angular)

---

## 🔐 Security Highlights

| Feature | Implementation | Security Level |
|---------|---------------|----------------|
| Authentication | HTTP-only Cookies | ✅ High |
| Password Storage | Bcrypt Hashing | ✅ High |
| CSRF Protection | Laravel Built-in | ✅ High |
| XSS Prevention | No localStorage tokens | ✅ High |
| Role Authorization | Database-level validation | ✅ High |
| Session Management | Server-side control | ✅ High |
| CORS | Whitelist specific domains | ✅ High |

---

## 📦 Prerequisites

- **PHP**: >= 8.2
- **Composer**: Latest version
- **MySQL**: >= 5.7 or MariaDB
- **Node.js**: >= 18.x (for frontend)
- **Laravel**: 12.x

### Installation Tools

```bash
# Check PHP version
php -v

# Check Composer
composer --version

# Check MySQL
mysql --version
```

---

## 🚀 Installation

### Step 1: Install Laravel

```bash
# Install Laravel Installer (one-time)
composer global require laravel/installer

# Create new project
Laravel new student-management-api

# Navigate to project
cd student-management-api
```

**Alternative method:**
```bash
composer create-project laravel/laravel student-management-api
```

---

### Step 2: Install Laravel Sanctum

```bash
php artisan install:api
```

This command will:
- Install the Sanctum package
- Publish Sanctum configuration
- Create `personal_access_tokens` migration
- Set up API routes

---

### Step 3: Database Configuration

Edit `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your-database-name
DB_USERNAME=root
DB_PASSWORD=

SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_DOMAIN=

SANCTUM_STATEFUL_DOMAINS=localhost:5173
```

**Create database:**

```bash
mysql -u root -p
CREATE DATABASE student_management_api;
exit;
```

---

## ⚙️ Configuration

### 1. CORS Configuration

Create/Edit `config/cors.php`:

```php
<?php

return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods' => ['*'],
    'allowed_origins' => ['http://localhost:5173'],
    'allowed_origins_patterns' => [],
    'allowed_headers' => ['*'],
    'exposed_headers' => [],
    'max_age' => 0,
    'supports_credentials' => true,
];
```

---

### 2. Bootstrap Middleware

Edit `bootstrap/app.php`:

```php
<?php

use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        api: __DIR__.'/../routes/api.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware) {
        $middleware->statefulApi();
        
        $middleware->api(prepend: [
            \Illuminate\Cookie\Middleware\EncryptCookies::class,
            \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
            \Illuminate\Session\Middleware\StartSession::class,
        ]);

        // CSRF exception for API routes
        $middleware->validateCsrfTokens(except: [
            'api/*',
        ]);
    })
    ->withExceptions(function (Exceptions $exceptions) {
        //
    })->create();
```

**Key points:**
- `statefulApi()` - Enables cookie-based auth for SPAs
- Session middleware - Required for authentication
- CSRF exception - API routes don't need CSRF token in request body

---

### 3. Session Configuration

Edit `config/session.php` (already configured by default):

```php
'driver' => env('SESSION_DRIVER', 'database'),
'lifetime' => env('SESSION_LIFETIME', 120),
'domain' => env('SESSION_DOMAIN'),
'secure' => env('SESSION_SECURE_COOKIE', false),
'http_only' => env('SESSION_HTTP_ONLY', true),
'same_site' => env('SESSION_SAME_SITE', 'lax'),
```

---

## 🗄️ Database Setup

### Step 1: Create Role Migration

```bash
php artisan make:migration add_role_to_users_table --table=users
```

Edit migration file `database/migrations/YYYY_MM_DD_add_role_to_users_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->enum('role', ['student', 'admin', 'editor'])
                  ->default('student')
                  ->after('email');
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropColumn('role');
        });
    }
};
```

---

### Step 2: Create Session Table

```bash
php artisan session:table
```

---

### Step 3: Run Migrations

```bash
php artisan migrate
```

Expected output:
```
INFO  Running migrations.
create_users_table ............................ DONE
create_cache_table ............................ DONE
create_jobs_table ............................. DONE
add_role_to_users_table ....................... DONE
create_personal_access_tokens_table ........... DONE
create_sessions_table ......................... DONE
```

---

### Step 4: Create Admin User

```bash
php artisan tinker
```

In Tinker console:

```php
$admin = new App\Models\User();
$admin->name = 'Super Admin';
$admin->email = 'admin@example.com';
$admin->password = bcrypt('admin123');
$admin->role = 'admin';
$admin->save();
exit
```

**Test credentials:**
- Email: `admin@example.com`
- Password: `admin123`

---

## 🎯 API Implementation

### Step 1: Create Auth Controller

```bash
php artisan make:controller AuthController
```

Edit `app/Http/Controllers/AuthController.php`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use App\Models\User;

class AuthController extends Controller
{
    /**
     * Admin/Editor Login
     */
    public function login(Request $request)
    {
        $credentials = $request->validate([
            'email' => 'required|email',
            'password' => 'required|string',
        ]);

        if (Auth::attempt($credentials)) {
            $user = Auth::user();

            // Only admin and editor can access
            if ($user->role === 'admin' || $user->role === 'editor') {
                $request->session()->regenerate();

                return response()->json([
                    'message' => 'Login successful',
                    'user' => $user,
                ], 200);
            } else {
                Auth::logout();
                return response()->json([
                    'message' => 'Unauthorized. Only admin or editor can access.',
                ], 403);
            }
        }

        return response()->json([
            'message' => 'Invalid credentials',
        ], 401);
    }

    /**
     * Get authenticated user
     */
    public function user(Request $request)
    {
        return response()->json([
            'user' => $request->user(),
        ], 200);
    }

    /**
     * Logout
     */
    public function logout(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return response()->json([
            'message' => 'Logged out successfully',
        ], 200);
    }
}
```

---

### Step 2: Define API Routes

Edit `routes/api.php`:

```php
<?php

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\AuthController;

// CSRF cookie route (session start er jonno)
Route::get('/sanctum/csrf-cookie', function (Request $request) {
    return response()->json(['message' => 'CSRF cookie set']);
});

// Public routes
Route::post('/admin/login', [AuthController::class, 'login']);

// Protected routes (authentication required)
Route::middleware('auth:sanctum')->group(function () {
    Route::get('/admin/user', [AuthController::class, 'user']);
    Route::post('/admin/logout', [AuthController::class, 'logout']);
});
```

---

## 📡 API Endpoints

### Public Endpoints

#### 1. Login
```http
POST /api/admin/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "admin123"
}
```

**Response (200):**
```json
{
  "message": "Login successful",
  "user": {
    "id": 1,
    "name": "Super Admin",
    "email": "admin@example.com",
    "role": "admin",
    "created_at": "2025-01-13T...",
    "updated_at": "2025-01-13T..."
  }
}
```

**Response (401 - Invalid credentials):**
```json
{
  "message": "Invalid credentials"
}
```

**Response (403 - Student role):**
```json
{
  "message": "Unauthorized. Only admin or editor can access."
}
```

---

### Protected Endpoints

#### 2. Get Current User
```http
GET /api/admin/user
Cookie: laravel_session=xxx
```

**Response (200):**
```json
{
  "user": {
    "id": 1,
    "name": "Super Admin",
    "email": "admin@example.com",
    "role": "admin"
  }
}
```

**Response (401 - Not authenticated):**
```json
{
  "message": "Unauthenticated."
}
```

---

#### 3. Logout
```http
POST /api/admin/logout
Cookie: laravel_session=xxx
```

**Response (200):**
```json
{
  "message": "Logged out successfully"
}
```

---

## 🎨 Frontend Integration (React)

### Step 1: Install Axios

```bash
npm install axios
```

---

### Step 2: Create Axios Instance

Create `src/api/axios.js`:

```javascript
import axios from 'axios';

const api = axios.create({
  baseURL: 'http://127.0.0.1:8000',
  withCredentials: true, // CRITICAL: Enable cookies
  headers: {
    'Accept': 'application/json',
    'Content-Type': 'application/json',
    'X-Requested-With': 'XMLHttpRequest',
  },
});

export default api;
```

**Important:** `withCredentials: true` is mandatory for cookie-based authentication.

---

### Step 3: Create Auth Context

Create `src/context/CreateContext.jsx`:

```javascript
import { createContext } from 'react';

export const CreateContext = createContext(null);
```

Create `src/context/AuthProvider.jsx`:

```javascript
import React, { useState } from 'react';
import { CreateContext } from './CreateContext';

const AuthProvider = ({ children }) => {
  const [user, setUser] = useState(null);

  const authInfo = {
    user,
    setUser,
  };

  return (
    <CreateContext.Provider value={authInfo}>
      {children}
    </CreateContext.Provider>
  );
};

export default AuthProvider;
```

Create `src/hooks/UseAuth.js`:

```javascript
import { useContext } from 'react';
import { CreateContext } from '../context/CreateContext';

const UseAuth = () => {
  return useContext(CreateContext);
};

export default UseAuth;
```

---

### Step 4: Login Component

Create `src/pages/Login.jsx`:

```javascript
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import api from '../api/axios';
import UseAuth from '../hooks/UseAuth';

const Login = () => {
const [error, setError] = useState("")
  const [loading, setLoading] = useState(false)
  const navigate = useNavigate()
  const { setUser } = UseAuth();


// Login.jsx এর handleLogin ফাংশনের ভিতরে

const handleLogin = async (e) => {
  e.preventDefault();
  setError("");
  setLoading(true);

  const form = e.target;
  const email = form.email.value;
  const password = form.password.value;

  try {
    // ১. প্রথমে CSRF কুকি জেনারেট করুন (এটি কুকি সেট করে দিবে)
    await api.get('/sanctum/csrf-cookie'); 

    // ২. এরপর লগইন রিকোয়েস্ট পাঠান
    const response = await api.post('/api/admin/login', {
      email,
      password,
    });

    setUser(response.data.user);
    localStorage.setItem('isLoggedIn', 'true');
    navigate('/dashboard');

  } catch (err) {
    console.error('Login error:', err);
    if (err.response) {
      setError(err.response.data.message || 'Login failed');
    } else {
      setError('Network error.');
    }
  } finally {
    setLoading(false);
  }
};

  return (
    <form onSubmit={handleLogin}>
      {error && <p style={{ color: 'red' }}>{error}</p>}
      
      <input type="email" name="email" required />
      <input type="password" name="password" required />
      
      <button type="submit" disabled={loading}>
        {loading ? 'Logging in...' : 'Login'}
      </button>
    </form>
  );
};

export default Login;
```

---

### Step 5: Private Route

Create `src/components/PrivateRoute.jsx`:

```javascript
import React, { useEffect, useState } from 'react';
import { Navigate } from 'react-router';
import api from '../api/axios';
import UseAuth from '../hooks/UseAuth';

const PrivateRoute = ({ children }) => {
  const [loading, setLoading] = useState(true);
  const { user, setUser } = UseAuth();

  useEffect(() => {
    const checkAuth = async () => {
      // Quick check: localStorage flag
      const isLoggedIn = localStorage.getItem('isLoggedIn');

      if (!isLoggedIn) {
        // No flag = definitely not logged in
        setLoading(false);
        return;
      }

      // Flag exists, but user not in context yet
      // Need to fetch from backend
      if (!user) {
        try {
          const response = await api.get('/api/admin/user');
          setUser(response.data.user);
        } catch (err) {
          // Cookie expired/invalid
          console.error('Auth check failed:', err);
          localStorage.removeItem('isLoggedIn');
          setUser(null);
        } finally {
          setLoading(false);
        }
      } else {
        // User already in context (from login)
        setLoading(false);
      }
    };

    checkAuth();
  }, [user, setUser]);

  // Show loading
  if (loading) {
    return (
      <div className='h-screen flex justify-center items-center text-red-500'>
        <span className="loading loading-bars loading-md"></span>
      </div>
    );
  }

  // Not authenticated
  if (!user) {
    return <Navigate to="/" />;
  }

  // Authenticated
  return children;
};

export default PrivateRoute;
```

---

### Step 6: Logout Function

```javascript
const [isProfileOpen, setIsProfileOpen] = useState(false);
  const [loggingOut, setLoggingOut] = useState(false);
  const dropdownRef = useRef(null);
  const { user, setUser } = UseAuth(); // ADD setUser
  const navigate = useNavigate(); // ADD THIS

  
  const handleSignOut = async () => {
    setLoggingOut(true);

    try {
      // Logout API call
      await api.post('/api/admin/logout');

      // Clear user from context
      setUser(null);

      // Navigate to login
      navigate('/');

    } catch (err) {
      console.error('Logout error:', err);
      // Even if error, clear locally and redirect
      setUser(null);
      navigate('/');
    } finally {
      setLoggingOut(false);
    }
  };
```

---

## 🧪 Testing

### Using Postman

#### 1. Login Test

```
POST http://127.0.0.1:8000/api/admin/login
Headers:
  Content-Type: application/json
  Accept: application/json

Body:
{
  "email": "admin@example.com",
  "password": "admin123"
}
```

#### 2. Get User Test

```
GET http://127.0.0.1:8000/api/admin/user
(Cookie automatically sent by Postman)
```

#### 3. Logout Test

```
POST http://127.0.0.1:8000/api/admin/logout
(Cookie automatically sent)
```

---

### Manual Browser Testing

1. **Start Laravel server:**
```bash
php artisan serve
```

2. **Start React dev server:**
```bash
npm run dev
```

3. **Test flow:**
   - Open `http://localhost:5173`
   - Login with admin credentials
   - Check browser cookies (F12 → Application → Cookies)
   - Refresh page (should stay logged in)
   - Logout (cookie should be cleared)

---

## 🚀 Production Deployment

### Environment Configuration

Edit `.env` for production:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://yourdomain.com

SESSION_SECURE_COOKIE=true
SESSION_DOMAIN=yourdomain.com

SANCTUM_STATEFUL_DOMAINS=yourdomain.com
```

---

### Security Checklist

- [ ] Enable HTTPS/SSL certificate
- [ ] Set `SESSION_SECURE_COOKIE=true`
- [ ] Set `APP_DEBUG=false`
- [ ] Configure proper `SESSION_DOMAIN`
- [ ] Add rate limiting to login route
- [ ] Setup proper CORS origins
- [ ] Enable database backups
- [ ] Setup monitoring/logging
- [ ] Use strong passwords
- [ ] Implement 2FA (optional)

---

### Rate Limiting (Production)

Edit `routes/api.php`:

```php
Route::post('/admin/login', [AuthController::class, 'login'])
    ->middleware('throttle:5,1'); // 5 attempts per minute
```

---

## 🔧 Troubleshooting

### Issue: CORS Error

**Solution:**
```bash
php artisan config:clear
php artisan cache:clear
```

Check `config/cors.php`:
```php
'allowed_origins' => ['http://localhost:5173'],
'supports_credentials' => true,
```

---

### Issue: 419 CSRF Token Mismatch

**Solution:**
- Ensure `withCredentials: true` in axios config
- Clear browser cookies
- Check `bootstrap/app.php` middleware configuration

---

### Issue: Cookie Not Set

**Solution:**
- Check `SESSION_DOMAIN` in `.env` (should be empty or `null` for localhost)
- Verify `same_site => 'lax'` in `config/session.php`
- Clear Laravel cache

---

### Issue: 401 Unauthorized on Protected Routes

**Solution:**
- Verify cookie is being sent (check Network tab in browser)
- Ensure session middleware is loaded
- Check user is actually logged in

---

## 📚 Additional Resources

- [Laravel Documentation](https://laravel.com/docs)
- [Laravel Sanctum Docs](https://laravel.com/docs/sanctum)
- [React Router Documentation](https://reactrouter.com)
- [Axios Documentation](https://axios-http.com)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 📄 License

This project is open-sourced software licensed under the MIT license.

---

## 👨‍💻 Author

Created with ❤️ for secure Laravel authentication

---

## ⭐ Star this repository

If this guide helped you, please give it a star!

---

**Happy Coding! 🚀**



