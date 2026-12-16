# Jessica J — Personal Portfolio

A responsive React + Vite portfolio with a teal/cream palette, dark mode, CSS 3D-inspired details, editable About text, skill filters, project search, and an email query form.

## Run locally
1. Install the current LTS version of Node.js from https://nodejs.org/.
2. Extract this ZIP and open the `jessica-portfolio` folder in VS Code.
3. Open a terminal in this folder and run `npm install`.
4. Run `npm run dev` and open the local address printed in the terminal (usually http://localhost:5173).
5. To create a production build, run `npm run build`; Vite creates the optimized website in `dist`.

## Project files
- `index.html` — browser title, description and page entry point.
- `src/main.jsx` — starts React and loads the CSS.
- `src/App.jsx` — page sections, content, navigation, filters, search and email interactions.
- `src/styles.css` — colors, layout, responsive design, dark mode, transitions and 3D-style effects.
- `public/jessica-profile.webp` — your supplied profile photograph.

## Editing
- Update the introduction, skills, project descriptions and project `link` values in `src/App.jsx`.
- The About section has an Edit this text button; to keep changes after reload, update the initial `about` text in `src/App.jsx`.
- Project links are blank until you add verified repository or demo URLs.
- Email and social profile URLs are defined near the top of `src/App.jsx`.
- The question form prepares an email in the visitor's default email application; they still press Send in that app.

The photo is copied directly into `public/` and displayed with CSS cropping only. The 3D look uses CSS perspective and layered shapes rather than a heavy 3D engine. Google Fonts load from the Google Fonts CDN, with sans-serif fallbacks.
