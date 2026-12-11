# Webpack Starter Template

A reusable JavaScript starter template for building vanilla JavaScript applications.

## Tools Included

- Webpack
- Webpack Dev Server
- ES Modules
- ESLint
- Prettier
- HTML and CSS processing

## Getting Started

1. Click **Use this template** on GitHub.
2. Create a new repository.
3. Clone the new repository to your computer.
4. Navigate into the project directory.
5. Run `npm install`.
6. Update the project name and description in `package.json`.
7. Run `npm run dev` to begin development.

## Available Commands

| Command | Description |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the development server with automatic updates |
| `npm run build` | Generate a production build in `dist/` |
| `npm run lint` | Check JavaScript code for linting errors |
| `npm run format` | Automatically format project files |
| `npm run format:check` | Check formatting without modifying files |

## Project Structure

- `src/` — Application source files
- `dist/` — Generated production files
- `webpack.config.js` — Webpack configuration
- `eslint.config.js` — ESLint configuration
- `.prettierrc` — Prettier configuration

## Recommended VS Code Extensions

- ESLint
- Prettier - Code formatter

Enable Format on Save and select Prettier as the default formatter.

## Notes

- Write and modify code inside `src/`, not `dist/`.
- Do not commit `node_modules/`, `dist/`, or sensitive environment files.
- Update this README with project-specific information when starting a new project.