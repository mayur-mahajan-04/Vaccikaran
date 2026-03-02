# Migration to Vite - Instructions

## Steps to Complete Migration

### 1. Remove old dependencies and install new ones
```bash
cd frontend
npm uninstall react-scripts
npm install
```

### 2. Delete old files (optional cleanup)
```bash
# Delete old index.js (we now use main.jsx)
del src\index.js

# Delete old public/index.html (we now use root index.html)
del public\index.html
```

### 3. Start the development server
```bash
npm start
# or
npm run dev
```

## What Changed

- ✅ Vite replaces Create React App (react-scripts)
- ✅ `index.html` moved from `public/` to root
- ✅ `src/index.js` renamed to `src/main.jsx`
- ✅ Scripts updated: `npm start` now runs Vite
- ✅ Port remains 3000 (no change needed)
- ✅ All existing code works without modification

## Benefits

- ⚡ Faster development server startup
- ⚡ Instant Hot Module Replacement (HMR)
- ⚡ Faster builds
- 📦 Smaller bundle sizes

## No Changes Required

- ✅ All React components work as-is
- ✅ Tailwind CSS configuration unchanged
- ✅ API calls and routing unchanged
- ✅ Environment variables work (use VITE_ prefix for new ones)
- ✅ All imports and file structure unchanged
