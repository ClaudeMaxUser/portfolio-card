# Arijit Biswas · Personal Profile Card

A responsive, single-file personal profile webpage for Arijit Biswas, Full-Stack Engineer.

## How to open

1. Keep `index.html` and `Arijit_Biswas_Resume.pdf` in the same folder.
2. Double-click `index.html` to open it in a modern web browser.

The résumé button depends on `Arijit_Biswas_Resume.pdf` being in the same folder as `index.html`.

## Features

- Responsive personal profile card with name, role, introduction, and core skills.
- Light/dark theme toggle with the selected theme saved locally.
- Four accent color options with the selected accent saved locally.
- Explore panel with profile statistics and featured projects.
- Clickable skills reveal showing the full technology list.
- Local time display with a greeting based on the visitor’s local hour.
- Clickable time display that switches between 12-hour and 24-hour formats.
- Keyboard shortcuts:
  - `T` toggles the theme.
  - `E` opens or closes the Explore panel.
  - `A` cycles through accent colors.
  - `?` opens the keyboard-shortcuts dialog.
- Accessible skip link, visible focus states, live status announcements, and reduced-motion support.
- Email, GitHub, project, and résumé links remain functional.

## Hidden details

Not everything on this page is visible at first glance. Curious visitors may find something extra.

## Technology

- HTML5
- CSS3, including responsive layout, custom properties, animations, and media queries
- Vanilla JavaScript
- `localStorage` for theme, accent, and time-format preferences, with safe fallbacks when storage is unavailable

## Testing

The following areas were tested:

- Desktop layout and interactions in a browser.
- Mobile layouts at approximately 375px and 430px widths.
- Light and dark themes.
- Accent color switching and persistence.
- Keyboard-only navigation, visible focus states, shortcuts, dialog Escape handling, and command input behavior.
- Local time updates, greeting changes, and 12-hour/24-hour switching.
- Explore panel, statistics reveals, project links, email link, GitHub link, and résumé download.
- Storage-blocked/private-browsing behavior through the safe storage fallbacks.
- Reduced-motion behavior.

