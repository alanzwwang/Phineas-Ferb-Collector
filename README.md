# Phineas and Ferb — Summer Collector 2

A fan-made 10,000-pack / 1,000,000-card collector game across 100 chapters. Static site — no server, build step, database or account required.

## Files

- `index.html` — page structure
- `styles.css` — all visual styling
- `game.js` — game logic, cards, packs, trivia and languages

Keep these three files together in the same folder.

## Publish with GitHub Pages

1. Create a **public** repository on GitHub (for example `phineas-ferb-collector`).
2. Upload `index.html`, `styles.css` and `game.js` to the **root** of the repository.
3. Commit the files.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
6. Choose branch **main** and folder **/ (root)**, then **Save**.
7. Wait 1–2 minutes. Your game will be at:

   `https://YOUR-USERNAME.github.io/YOUR-REPO/`

   If the repository is named `YOUR-USERNAME.github.io`, the URL is:

   `https://YOUR-USERNAME.github.io/`

HTTPS is automatic. A private repository requires GitHub Pro to use Pages.

To update the game later, replace the three files and commit again; Pages redeploys automatically.

## Languages

Use the globe button in the top-right corner. Ten interface languages:

English, 中文, Español, Italiano, Français, 日本語, Deutsch, Português, 한국어, Русский

The interface and navigation are translated, along with the 100 hand-named packs. Generated pack names (from pack 11 of each chapter onwards), card names and the 110 trivia questions/answers remain in English.

## Notes

- Progress saves in the browser's localStorage for the URL you use. A different domain or path is a different save.
- Coins are earned while the game tab is open and visible. While it is closed you still earn: 50% of your rate for the first 2 hours, 25% from 2 to 24 hours, then 10% with no time limit. A welcome-back summary breaks down what each tier added. Only the five equipped cards earn.
- Upgrade timers keep counting down while the tab is closed. Several upgrades can run at once — start as many as you can afford; each card can only be in one upgrade at a time.
- Packs costing 1 quadrillion (Qa) or less give 5 cards per open — 6,842 packs. The 3,158 packs above that, ending with The Sextillion Pack (1Sx), give 1 card.
- Every card in every pack is a brand-new character: 1,000,000 original characters across 10,000 packs (100 per pack), each with its own generated name, art variant and colour. The final Sextillion Pack's 100-card pool is headed by the ten stars (Phineas, Ferb, Candace, Meap, Isabella, Perry, Doofenshmirtz, Baljeet, Buford, Stacy).
- Sell unwanted cards for 10% of their pack's price: open a card and use **Sell**, or use **Sell duplicates** in the collection to clear spare copies in one go. Equipped cards and cards mid-upgrade are protected.
- The Top 10 rivals are simulated locally; no server is used.
- Coin balances use exact big-integer accounting and are saved as exact digit strings, so purchases deduct the full price and survive reloads even at sextillion scale. The pack summary shows what you spent and your new balance.
- The bottom-left credit links to the original idea's site: https://sweet-taffy-2e2425.netlify.app
- The bottom-right corner reads **"Generated with Zhipu AI"**.
- **Bulk buy**: open any pack window, type how many packs you want (1–500) and press Buy — it shows the total cost first, then a summary with rarity counts and your best pull.
- Current version: **4.4.9**. On the first visit after each release the game shows a "NEW!!! Update" card listing what changed plus the full version history; the version is also printed in the footer.
- Every player now has **5 permanent ⚡ lab skips**: open the Lab and press Skip on a running upgrade to finish it instantly. Tokens are saved with your progress.
- Base card income is capped at **10 quadrillion/sec (10Qa)** per card. The Upgrade-inator lab multiplies a card by ×2 or ×5, so a lab-buffed card can reach **50Qa/sec**.
- **Special Shop**: buy lab skips in bulk (1–5 at a time, each skip doubles the next price) or random cards in bulk (1–100, cheaper per card at 2 / 5 / 10 / 50+: 60% / 55% / 50% / 45% / 40% of the anchor) from your best pack. Prices follow your wallet at the moment: the anchor is the highest of your best pack's price, 5 minutes of your income, and 2% of the coins you currently hold. Sell back purchased lab skips and shop-bought cards for **1/10 of what you paid** (equipped cards and cards mid-upgrade are protected; the 5 free starter skips cannot be sold).
- The final pack, The Sextillion Pack, costs **1Sx** (1e21) — the highest price in the game.
- The game has **100 chapters** of 100 packs each (10,000 cards per chapter), grouped into **10 big groups** — Summer Starts, Danville Days, … Trillion Club — with chapters I–X inside each group.
- Card art is **realistic flat illustration**: oaks, pines, flowers, mushrooms, cacti, birds, fish, cats, dogs, bears, foxes, frogs, turtles, snails, butterflies, bees, robots, rockets, cars, houses, clouds, mountains, boats, lighthouses and windmills. Each character's name matches its picture (e.g. "Xandur Flower").
