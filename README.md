# Just Friends… Apparently

A mobile-friendly two-player pub game. It is a static website: no build tools, accounts, server, or dependencies required.

## Secret word
The playful entry-screen passcode is `apparently`. To change it, open `index.html` and edit the `GAME_PASSCODE` value in the script.

**Important:** this is a fun front-door screen, not real security. The passcode is stored in the page's JavaScript and can be viewed by anyone who inspects the source. Don't use it to protect private information.

## Publish with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide your public website URL after deployment.

## Features
- Animated welcome / passcode screen, ambient glow and sparkle effects
- Challenge cards reveal with staggered motion; random challenge roulette animation
- Animated score pop-ups, pass-token feedback and level-unlock confetti
- Reduced-motion accessibility support
- Four challenge levels that unlock in sequence
- Scoreboard and three pass tokens per player
- Random challenge generator
- Responsive design for phones

The scoreboard resets if the page is refreshed. The passcode gate is client-side only and is not intended for genuine access control.


### Mystery challenge cards
All 32 challenges start hidden. Tap a card to reveal its challenge with a pop animation. The random challenge generator continues to reveal a randomly selected challenge directly.
