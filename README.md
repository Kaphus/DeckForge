# Deck Forge

A free Magic: The Gathering **Commander deck builder** that builds a 100-card deck from the cards **you already own**.

**Live app:** https://kaphus.github.io/DeckForge/

Paste your collection, pick a commander, choose a power level and a deck plan, and Deck Forge builds a deck from your own cards, then checks it against typical deckbuilding numbers.

No account. No server. No tracking. Everything runs in your browser and your data stays on your device.

---

## What it does

1. **Reads your collection.** Paste a text list (`1 Sol Ring`) or import a CSV from Moxfield, Archidekt or ManaBox. Card data comes from Scryfall.
2. **Finds your commander.** Type a name. The app reads its colour identity and Commander legality.
3. **Filters by colour and legality.** Only cards inside the commander's colour identity (or a narrower set you choose) and legal in Commander are used.
4. **Respects the Commander Brackets.** Pick bracket 1 to 5. The app applies the limits for game changers, fast mana, extra turns, mass land denial and two-card combos.
5. **Builds around a deck plan.** Pick a plan and the app enforces minimums for it (see the table below).
6. **Learns from pro decks (optional).** Paste several decklists of the deck you want. The app averages them (lands, ramp, draw, removal, card types) and boosts the cards that appear in many of them.
7. **Finds combos.** It looks for combos in your collection through Commander Spellbook, adds a small built-in list, and lets you type your own.
8. **Shows the deck Moxfield-style.** Columns by type, hover preview, click for a big card view, or switch to a card-image grid.
9. **Checks the result.** It shows a plan check, a deck check, the mana curve and mana sources per colour.

---

## Features in detail

### Collection and card data
- Paste a list or import a CSV (up to 2 MB). Set codes and tags such as `(CMD) 259 *F*` are removed automatically.
- Cards are looked up on Scryfall in batches and saved in your browser, so the next visit is instant.
- Cards that cannot be found are listed so you can fix the spelling.
- Basic lands are free: the app adds as many as it needs.

### Commander and power level
- **Colours:** switch colours off to build a narrower deck than the commander allows.
- **Brackets (December 2026 update):**

| Bracket | Name | Main limits used by the app |
|---|---|---|
| 1 | Exhibition | No game changers, no combos |
| 2 | Battlecruiser | No game changers, no combos |
| 3 | Clash | Up to 3 game changers, no permanent fast mana, no two-card combos |
| 4 | High-Power | Up to 6 game changers, up to 3 permanent fast mana |
| 5 | Unlimited | No restrictions (includes cEDH) |

- Mass land denial is excluded below bracket 5, and only one extra-turn card is used below bracket 4.
- Game changer flags come from Scryfall, so list changes appear automatically once Scryfall updates.
- The bracket rules in the app are simplified. Always talk to your table first (Rule 0).

### Deck plans (enforced)
Pick one plan and the app requires a minimum number of plan cards, adds protection pieces and finishers, and gives plan cards a score bonus.

| Plan | Minimum plan cards |
|---|---|
| Storm / Spellslinger | 28 (and 25 instants + sorceries) |
| Tokens | 28 |
| +1/+1 Counters | 26 |
| Aristocrats / Sacrifice | 26 |
| Graveyard / Reanimator | 18 |
| Artifacts | 28 |
| Enchantments | 26 |
| Voltron | 16 (and 6 protection pieces) |
| Lifegain | 22 |
| Landfall / Lands | 14 |
| Blink / Enter the battlefield | 22 |
| Tribal | 22 (uses the commander's creature types) |
| Stompy | 25 creatures |

Some minimums come from published guides (Spellslinger, Graveyard, Tribal, Landfall, Stompy). The others are estimates, and the app says which is which. You can also tick extra synergy themes and add your own keywords.

### Pro decks
Paste one deck at a time and press **Add deck** (up to 10). The app then:
- shows the average lands, ramp, draw, removal, wipes, card types and mana value,
- lists the most common cards and whether you own them (a ready shopping list),
- suggests which plan the decks look like,
- boosts cards found in many pro decks, and uses the averages for its quotas and land count.

### Combos
- Popular combos for your colours are fetched from Commander Spellbook and kept only if you own every card.
- A small built-in list of well-known combos is added as a backup.
- Your own combos can be typed in, one per line (`Card A + Card B`).
- Bracket 3 uses only combos of 3 or more cards. Brackets 1 and 2 use none.

### Mana base
- Nonbasic lands are chosen from your collection by colour production and popularity.
- Basics are split by colour symbols, then rebalanced until every colour reaches its source target.

### The deck view
- **Text or Images**, grouped by **Type** or by **Role**.
- **Hover** a name to see the card. **Click** to open the big view with rules text, set, rarity, artist, Commander legality, EDHREC rank and **why the card is in your deck**.
- Prev / Next buttons, arrow keys and Esc work in the big view.

### Checks
- **Plan check:** plan cards, protection, finishers, and tips for the plan.
- **Deck check:** lands, ramp, draw, removal, wipes, average mana value, tutors, game changers and fast mana against typical numbers for the bracket.
- **Mana curve** with cheap and expensive spell shares.
- **Mana sources by colour** against a target.

### Export
- Copy the deck list, or download it as a `.txt` file.
- **Copy shortlist for Claude** copies the deck plus your other on-colour cards, ready to paste into an AI chat for a final review.

---

## Privacy and security

- **Runs entirely in your browser.** There is no server and no database.
- Your collection, saved cards, pro decks and own combos are stored only in your browser (`localStorage`). Use **Clear saved data** to remove them.
- Network requests go only to **Scryfall** (card data and images) and **Commander Spellbook** (combos). No cookies are sent.
- A strict **Content Security Policy** blocks everything else: no external scripts, no inline event handlers, no form posts.
- Card text from the internet is shown as plain text, never as HTML.

---

## How to use it

1. Open the live app.
2. Paste your collection (or import a CSV) and press **Check cards**.
3. Type a commander and press **Find**.
4. Pick a bracket, a deck plan and, optionally, themes and pro decks.
5. Press **Build deck**.
6. Review the plan check and deck check, swap cards you dislike, and copy the list.

You can also download `index.html` and open it from your computer. It is a single file.

---

## Limitations

- **It scores and applies rules. It does not truly understand card interactions.** Use the Claude shortlist or a site like Moxfield for a final review.
- The typical numbers (ramp, draw and so on) are medians from public deck data and are guidelines.
- Plan fit and roles are detected from card text, so some cards can be missed or mislabelled.
- Partner commanders are not supported yet.
- Scryfall may be blocked on some networks (for example workplaces). Card lookups and images need access to it.
- If your collection has too few cards for a plan, the app says so instead of filling the deck with unrelated cards.

---

## Built with

A single HTML file with plain JavaScript. No framework, no build step, no dependencies.

## Credits

- Card data and images: [Scryfall](https://scryfall.com)
- Combos: [Commander Spellbook](https://commanderspellbook.com)
- Deckbuilding numbers: public guides and deck statistics. The app lists its sources in the Rules section.

## Disclaimer

Deck Forge is unofficial fan content, free to use, and is not affiliated with or endorsed by Wizards of the Coast. Magic: The Gathering and its card images are property of Wizards of the Coast.
