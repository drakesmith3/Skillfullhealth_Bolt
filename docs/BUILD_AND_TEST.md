# Build and test reference

This file documents the commands that actually exist in package.json.

## Commands

| Command | What it does |
| --- | --- |
| 
pm run dev | Vite development server |
| 
pm run build | Production build |
| 
pm run build:dev | Development-mode build |
| 
pm run lint | ESLint over the project |
| 
pm run preview | Preview a production build |
| 
pm run server | Conversation API server (pi/create-conversation.js) |
| 
pm run dev:full | API server and Vite together (requires concurrently) |
| 
pm run storybook | Storybook on port 6006 |
| 
pm run build-storybook | Static Storybook build |
| 
pm run chromatic | Publish Storybook to Chromatic |

## Chromatic authentication

The chromatic script no longer embeds a project token. Export
CHROMATIC_PROJECT_TOKEN in your environment or CI secret store before
running it. See .env.example for the variable name.

## Repository layout

- src/ - React/TypeScript application source
- pi/ - conversation API server
- database/ - database setup scripts
- docs/ - additional project documentation
- .storybook/ - Storybook configuration
- public/ - static assets

## Notes

Configuration constants live in src/config/constants.ts. Values named
AUTH_TOKEN there are storage-key names, not credentials.
