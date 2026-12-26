# FlyerForge

FlyerForge is a web-first, Android-ready flyer design SaaS for churches, businesses, event organizers, designers and individuals.

## Phase 1 foundation
- Responsive creative workspace dashboard
- Workspace navigation and project overview
- Search and category filtering for recent projects
- AI Studio entry point and template category shortcuts
- React + TypeScript + Vite foundation

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Product principles
- AI-generated designs should become editable layers, not flattened images.
- Uploaded portraits must remain unchanged unless the user explicitly asks for photo editing.
- Keep original assets and project versions safe.
- Responsive web experience first; Android packaging follows once the editor is stable.

## Roadmap
1. Foundation dashboard (current)
2. Project persistence, authentication and template management
3. Layer-based editor with undo/redo and export
4. AI-assisted editable layout generation
5. Supabase cloud sync, billing and Android app
