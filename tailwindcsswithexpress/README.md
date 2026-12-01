# TailwindCSS v4 + Express.js (pure JavaScript)

Example project demonstrating how to integrate **Tailwind CSS v4.x** with **Express** and **EJS** using modern ES6 modules - no React, Vue, PostCSS, or extra build frameworks required.

📖 **Full Step-by-Step Guide:** [TailwindCSS v4.x meets Express](https://blog.keenthinker.com/tailwindcss-meets-express-a-guide-to-effortles-styling-with-pure-javascript-and-without-extra-frameworks)

## Features
- **Tailwind CSS v4.x** using `@tailwindcss/cli` (zero `tailwind.config.js` or PostCSS setup)
- **ES6 Modules** (`"type": "module"`)
- **Zero-dependency live development** using `node --watch` and `@tailwindcss/cli --watch`

## Getting Started

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Build CSS and start the server:**
   ```bash
   npm run serve
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Live development mode

To automatically rebuild CSS and restart the server on file changes, run these two scripts in parallel (in separate terminals):

```bash
# Terminal 1: Watch and compile Tailwind CSS
npm run tailwind:css-cont

# Terminal 2: Watch and auto-restart Express server
npm run serve-cont
```
