# Brick Game in the Saxon Planner

This is vue-tetris by Binaryify (github.com/Binaryify/vue-tetris, MIT licence, see LICENSE): the project's own built site (`docs/` on `master`), with these changes:

- The page opens in English (`default` language `en` instead of `cn`) and the English and French titles read "B R I C K" and "BRICK GAME" instead of the trademarked name.
- The viewport tag is added with `createElement` instead of `document.write`, so the page survives having its scripts run after the save restore.
- The QR code to the original site is hidden (`.qr{display:none}` at the end of the CSS), its address emptied and its picture removed; source maps are not copied.
- One script in `index.html` focuses the page on a pointer press: the game cancels every `mousedown`, so a click never moved keyboard focus into the planner's game frame and the arrow keys did nothing.
- The keyboard guides beside the console are hidden when the window is not wide enough for them (`@media (max-aspect-ratio:3/2)`, at the end of the CSS): they sat past the right edge and made the page wider than its window.
