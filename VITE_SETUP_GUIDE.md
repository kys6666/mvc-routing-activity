# Laravel 12 Vite Setup Complete Guide

## Problem Solved ✅

**Error**: `Illuminate\Foundation\ViteManifestNotFoundException`  
**Cause**: Vite manifest file missing because build wasn't run  
**Status**: Fixed by running `npm run build`

---

## How Laravel Detects Vite Manifest

Laravel uses the `laravel-vite-plugin` which checks for assets in TWO modes:

### 1. **Development Mode** 🔄 (Recommended for Development)
- **Trigger**: When `php artisan serve` is running + `npm run dev` is running
- **Detection**: Looks for `public/hot` file (automatically created by Vite dev server)
- **Benefits**: 
  - Hot Module Replacement (HMR) - instant updates without page refresh
  - Fast development experience
  - No need to rebuild after changes

### 2. **Production Mode** 📦 (For Deployment)
- **Trigger**: When deploying to production
- **Detection**: Looks for `public/build/manifest.json`
- **Process**:
  - `npm run build` creates the manifest.json
  - All assets are optimized and hashed
  - Asset paths are updated in manifest.json

### 3. **Fallback Check** (In Blade Views)
```blade
@if (file_exists(public_path('build/manifest.json')) || file_exists(public_path('hot')))
    @vite(['resources/css/app.css', 'resources/js/app.js'])
@else
    <!-- Inline fallback styles -->
@endif
```

---

## Your Current Configuration

### ✅ `vite.config.js` - Correct

```javascript
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,  // Auto-refresh on file changes
        }),
        tailwindcss(),
    ],
    server: {
        watch: {
            ignored: ['**/storage/framework/views/**'],  // Don't watch generated views
        },
    },
});
```

### ✅ `package.json` - Correct

```json
{
    "scripts": {
        "dev": "vite",              // Start dev server with HMR
        "build": "vite build"       // Production build
    },
    "devDependencies": {
        "laravel-vite-plugin": "^2.0.0",
        "vite": "^7.0.7",
        "tailwindcss": "^4.0.0"
    }
}
```

### ✅ `.env` - Correct

```dotenv
APP_ENV=local              # App is in LOCAL (development) mode
APP_DEBUG=true             # Debug mode enabled for development
APP_URL=http://localhost
```

---

## How to Use Going Forward

### **For Development** (RECOMMENDED)

Run both in separate terminals:

**Terminal 1** - Laravel Server:
```bash
php artisan serve
# Expected output: Laravel development server started at http://127.0.0.1:8000
```

**Terminal 2** - Vite Dev Server:
```bash
npm run dev
# Expected output: VITE v7.3.1  ready in 123 ms ➜  Local:   http://localhost:5173/
```

**What Happens**:
- Vite dev server runs on port 5173 (or next available)
- Creates `public/hot` file
- Any CSS/JS changes instantly reload in browser
- No manual rebuild needed

---

### **For Production** (Before Deployment)

Run this command once:
```bash
npm run build
```

**What Happens**:
- Creates `public/build/manifest.json`
- Generates optimized CSS/JS files with content hash
- Example: `app-DzbpcXy1.css`, `app-BuG9aa18.js`
- Ready for deployment

**Example manifest.json**:
```json
{
  "resources/css/app.css": {
    "file": "assets/app-DzbpcXy1.css",
    "src": "resources/css/app.css"
  },
  "resources/js/app.js": {
    "file": "assets/app-BuG9aa18.js",
    "src": "resources/js/app.js"
  }
}
```

---

## Step-by-Step: First Time Setup

1. **Clone/Setup Project**
   ```bash
   composer install
   npm install
   cp .env.example .env
   php artisan key:generate
   ```

2. **Development Mode** (if developing locally)
   ```bash
   # Terminal 1
   php artisan serve
   
   # Terminal 2
   npm run dev
   
   # Visit: http://127.0.0.1:8000
   ```

3. **Production Deploy** (before pushing to prod)
   ```bash
   npm run build
   # Commit public/build/manifest.json to git
   ```

---

## Troubleshooting Common Issues

### ❌ Issue: Vite manifest not found + public/hot doesn't exist
**Cause**: `npm run dev` not running
**Fix**: Start Vite dev server in a separate terminal
```bash
npm run dev
```

### ❌ Issue: Changes to CSS/JS not appearing
**Cause**: Hot reload not working
**Fix**: Make sure both servers are running
```bash
# Check if public/hot file exists
ls public/hot    # macOS/Linux
dir public\hot   # Windows
```

### ❌ Issue: Getting old cached assets
**Cause**: Browser cache
**Fix**: 
```bash
# Hard refresh in browser: Ctrl+Shift+R (Windows/Linux) or Cmd+Shift+R (Mac)
# Or clear browser cache entirely
```

### ❌ Issue: Production build looks broken
**Cause**: manifest.json not regenerated
**Fix**: Rebuild before deploying
```bash
npm run build
git add public/build/
git commit -m "Rebuild assets for production"
```

---

## Using @vite Directive in Blade Views

### ✅ Correct Way (with fallback)

```blade
@if (file_exists(public_path('build/manifest.json')) || file_exists(public_path('hot')))
    @vite(['resources/css/app.css', 'resources/js/app.js'])
@else
    <!-- Fallback inline styles -->
    <style>
        body { font-family: sans-serif; }
    </style>
@endif
```

### ✅ Alternative: Using Vite Service Provider

In `app/Providers/AppServiceProvider.php` or `bootstrap/app.php`:

```php
// Laravel 12+ (using bootstrap file)
if (file_exists(public_path('hot'))) {
    define('VITE_DEV_SERVER', true);
}
```

Then use conditionally in views:
```blade
@if (defined('VITE_DEV_SERVER') || file_exists(public_path('build/manifest.json')))
    @vite(['resources/css/app.css', 'resources/js/app.js'])
@endif
```

---

## Best Practices

✅ **Do**:
- Keep `npm run dev` running during development
- Run `npm run build` before pushing to production
- Check that `public/build/manifest.json` exists before deploying
- Use fallback styles in Blade views
- Commit `public/build/` to version control (binary files tracked)

❌ **Don't**:
- Don't run only `php artisan serve` without `npm run dev` in development
- Don't skip `npm run build` when deploying
- Don't delete `public/build/` folder or manifest.json in production
- Don't commit `node_modules/` - use `.gitignore`

---

## Quick Reference

| Task | Command | Environment |
|------|---------|-------------|
| Install dependencies | `npm install` | Local |
| Start dev server | `npm run dev` | Local (Terminal 2) |
| Start Laravel | `php artisan serve` | Local (Terminal 1) |
| Production build | `npm run build` | Before deployment |
| Check hot file | `ls public/hot` | anytime |
| Check manifest | `ls public/build/manifest.json` | anytime |

---

## Environment Variables (.env)

For Laravel 12, these settings affect Vite:

```dotenv
# Development
APP_ENV=local          # Tells Laravel we're developing
APP_DEBUG=true         # Show detailed errors
VITE_ASSET_URL=        # Usually empty in local dev (uses Vite default)

# Production
APP_ENV=production     # Tell Laravel we're in production
APP_DEBUG=false        # Hide errors from users
VITE_ASSET_URL=/       # Usually root path, or CDN URL if using one
```

---

## Summary

**Your Setup**: ✅ Perfect for Laravel 12!
- vite.config.js: Configured correctly with laravel-vite-plugin
- package.json: Has dev and build scripts
- .env: Set to local development mode

**What was missing**: The build output (manifest.json)

**Solution**:
1. ✅ **Done**: `npm run build` - Generated manifest.json
2. **Next**: For development, run `npm run dev` in separate terminal
3. **Each deploy**: Run `npm run build` before pushing to production

---

Generated: March 2, 2026 | Laravel 12 | PHP 8.2 | Vite 7.3.1
