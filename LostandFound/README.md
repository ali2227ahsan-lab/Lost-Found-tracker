# Enhanced Vite React TypeScript Template

This template includes built-in detection for missing CSS variables between your Tailwind config and CSS files.

## Features

- **CSS Variable Detection**: Automatically detects if CSS variables referenced in `tailwind.config.cjs` are defined in `src/index.css`
- **Enhanced Linting**: Includes ESLint, Stylelint, and custom CSS variable validation
- **Shadcn/ui**: Pre-configured with all Shadcn components
- **Modern Stack**: Vite + React + TypeScript + Tailwind CSS

## Available Scripts

```bash
# Run all linting (includes CSS variable check)
npm run lint

# Check only CSS variables
npm run check:css-vars

# Individual linting
npm run lint:js    # ESLint
npm run lint:css   # Stylelint
```

## CSS Variable Detection

The template includes a custom script that:

1. **Parses `tailwind.config.cjs`** to find all `var(--variable)` references
2. **Parses `src/index.css`** to find all defined CSS variables (`--variable:`)
3. **Cross-references** them to find missing definitions
4. **Reports undefined variables** with clear error messages

### Example Output

When CSS variables are missing:
```
❌ Undefined CSS variables found in tailwind.config.cjs:
   --sidebar-background
   --sidebar-foreground
   --sidebar-primary

Add these variables to src/index.css
```

When all variables are defined:
```
✅ All CSS variables in tailwind.config.cjs are defined
```

## How It Works

The detection happens during the `npm run lint` command, which will:
- Exit with error code 1 if undefined variables are found
- Show exactly which variables need to be added to your CSS file
- Integrate seamlessly with your development workflow

This prevents runtime CSS issues where Tailwind classes reference undefined CSS variables.

## Deploying Frontend (Vercel)

Quick steps to build locally and deploy the frontend to Vercel. The app is a Vite React project — the build output directory is `dist`.

- Build locally:

```bash
npm install
npm run build
# Optional preview:
npm run preview
```

- Vercel deploy (recommended):
   - Import your repository into Vercel and select the project root.
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Add Env Var (if your app connects to a socket server):
      - `VITE_SOCKET_URL` = `https://your-socket-server.example` (or leave unset to use the local fallback)

- Local env file example (for development):

```
# .env.local
VITE_SOCKET_URL=https://your-socket-server.example
```

Notes:
- Vite exposes env vars prefixed with `VITE_` to the client; `VITE_SOCKET_URL` is used in the code with a `http://localhost:5000` fallback.
- After deploying, open the Vercel URL and verify any live socket features work with your server URL.