# Pente Coach

A Pente game you play in the browser against the computer.

**Play online:** https://codjdn.github.io/Pente/

You can also open `index.html` in any browser; no install needed.

- **Three strength levels**: Easy, Medium and Hard.
- **Win odds**: a live "chance to win" meter, plus a chart of how your odds changed during the game.
- **Move coach**: every move you make is rated (Best, Good, Inaccuracy, Mistake, Blunder) with a short explanation, and the board marks a better move when there was one.
- **Danger alerts**: rings on the board show where the computer could win, where it could capture your stones, and open threes you should block.
- Hint and Undo buttons, captured-pair counters, and a move list with board coordinates.
- Works with a mouse, a keyboard (arrow keys and Enter) or a touchscreen (tap to preview, tap again to place). Your game is saved in the browser.

Rules: get five stones in a row, or capture five pairs. You capture by trapping exactly two enemy stones between two of yours.

## Publishing

The workflow in `.github/workflows/pages.yml` publishes `index.html` to GitHub Pages on every push. One-time setup: in the repository's **Settings → Pages**, set **Source** to **GitHub Actions**.
