# FlyerForge

FlyerForge is a web-first, Android-ready flyer design product for churches, businesses, event organisers, designers and individuals.

## Current prototype

- Responsive dark creative workspace dashboard.
- Create new flyer projects from a simple starter.
- Edit project name, headline, supporting text, background colour and accent colour.
- Save projects in browser local storage on the current device/browser.
- Search and filter projects by category.
- Export the current starter composition as an SVG file.
- Responsive editor layout for desktop and mobile browsers.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Production build

```bash
npm run build
```

## Important prototype limitations

- There is no authentication, cloud database, remote backup, or cross-device sync yet. Local browser storage can be cleared by the browser and does not follow the user to another device.
- The editor is an early text-and-colour starter, not yet a full drag-and-drop, multi-layer design editor.
- SVG export exports the current starter composition. PNG/PDF export, uploaded images, image cropping, layers, undo/redo and typography controls are not implemented yet.
- AI Studio is a planned feature; no AI provider or generation API is connected.
- Android packaging has not been created yet.
- No subscription, payment, or pricing functionality is active.

## Product principles

- AI-generated designs should become editable layers, not flattened images.
- Uploaded portraits should remain unchanged unless the user explicitly asks for photo editing.
- Keep original assets and project versions safe.
- Build and verify the web editor before packaging the Android app.

## Next milestones

1. Expand the editor into a true multi-layer canvas with image upload, drag/resize, text styling, undo/redo and PNG/PDF export.
2. Add authentication, Supabase project storage, secure file storage and cloud sync.
3. Add a template library and brand kits.
4. Connect AI-assisted layout generation that produces editable elements.
5. Add billing only after plan entitlements and payment handling are implemented and tested.
6. Package the stable web experience for Android and test on real devices.
