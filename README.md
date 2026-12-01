# Mascot Assistant

An experimental interactive 3D desktop mascot for Windows, exploring user interaction and state management.

**Technologies:** JavaScript, Node.js, Electron, Three.js and Vite.

## Structure
- `main.js` and `preload.js`: Electron desktop process and bridge.
- `mascote-renderer/`: Three.js renderer, GLTF loading and mascot state logic.

## Development and packaging
Install dependencies in the root and renderer folders. Build the renderer before packaging the desktop app.

```bash
npm install
cd mascote-renderer
npm install
npm run build
cd ..
npm start
```

To build the Windows installer, use PowerShell:

```powershell
$env:CSC_IDENTITY_AUTO_DISCOVERY="false"
npm run build
```

The existing packaging configuration creates an unsigned learning build. The prototype is not a production-ready desktop assistant. Three clicks close the application, as described in the original notes.
