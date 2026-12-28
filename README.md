# Bel suol d'amore — Rulebook

A 2-player strategic game

**Players:** 2 · **Time:** ~45 minutes · **Ages:** 12+ · **Theme:** abstract strategy

A classical duel of topology: one player owns the **lines** of the grid, the other owns the **spaces between them**.

---

## 1. Overview

- The **Imperial player** commands units that live on the grid's **nodes** (intersections) and move along **grid lines**.
- The **Insurgent player** commands fighters that live in the **cells** (the squares between the lines) and move through the spaces.
- **Imperial goal:** secure a majority of nodes (25 of 49 on the 7×7 board).
- **Insurgent goal:** prevent that until the end of round 12.

## 2. Components

- A 7×7 grid of nodes (49 nodes, 36 cells).
- Imperial units (blue tokens, start with 5).
- Insurgent fighters (orange tokens, start with 6).
- Imperial deck (18 cards) and Insurgent deck (18 cards).
- Action point (AP) markers.

### Setup

- Imperial units start on the 5 central nodes of the **top edge**. Those 5 nodes begin **held**.
- Insurgent fighters start in 6 cells of the **south zone** (the bottom three rows of cells).
- Each player draws 3 cards. The Imperial player takes the first turn of round 1.

## 3. Turn Structure

On your turn you receive **3 AP** and **draw 1 card** (hand limit 5; excess draws are discarded). Spend AP freely in any order:

| Action | Cost | Effect |
|---|---|---|
| Move | 1 AP | Move one of your units one step along its movement space (see §4). |
| Attack | 1 AP | Attack an enemy in an adjacent space (see §5). |
| Liberate (Insurgent only) | 1 AP | Remove the *held* marker from an adjacent, unoccupied held node. |
| Deploy | 2 AP | Place a new unit in your home zone (top edge node / south-zone cell). |
| Play card | Card cost | See §6. |

**End of round:** after the Insurgent player's turn, the round counter advances. After the Insurgent player's turn of round 12, the game ends.

## 4. Movement

- **Imperial units** move from a node to an **orthogonally adjacent node** (one grid line per step). They may never enter a cell or cross it diagonally.
- **Insurgent fighters** move from a cell to an **orthogonally adjacent cell** (sharing an edge). They may never sit on a node or a line.

## 5. Control & Combat

### Node control (the core loop)

- A node is **contested** if any insurgent fighter occupies one of the (up to 4) cells touching it.
- Whenever an imperial unit stands on an **uncontested** node, that node immediately becomes **held** (indigo marker).
- Held markers **persist** even if the unit leaves. The board remembers.
- A held marker is removed only by: a successful insurgent attack on a unit on that node, or the **Liberate** action against an unoccupied held node.
- An insurgent standing adjacent to a held node therefore does nothing by itself: contesting prevents *new* holds, but removing an old hold costs an action.

### Combat

An attack costs 1 AP and can target any enemy in an adjacent space:

- Imperial unit → any fighter in a cell touching its node.
- Insurgent fighter → any unit on a node touching its cell.

Roll one die for each side and add it to that side's power:

> **Attacker: 2 + d6** vs **Defender: 2 + d6**

- Higher total destroys the enemy unit.
- Tie: stalemate, nothing is destroyed.
- If a defender is destroyed on its own space, the attacker does **not** advance; it only clears the space.

## 6. The Cards

Draw 1 per turn (hand limit 5). Playing a card costs its AP value.

### Imperial deck (3 copies each)

| Card | Cost | Effect |
|---|---|---|
| Reinforcements | 2 | Deploy 2 units on empty top-edge nodes. |
| Armored Column | 1 | One unit gets up to 3 free moves this turn. |
| Airlift | 2 | Relocate a unit to any held node. |
| Sweep | 2 | One unit attacks **every** adjacent cell at +1 power. |
| Propaganda | 1 | Gain +1 AP this turn. |
| Intel | 1 | Draw 2 cards. |

### Insurgent deck (3 copies each)

| Card | Cost | Effect |
|---|---|---|
| Recruits | 2 | Deploy 2 fighters in empty south-zone cells. |
| Tunnel Network | 1 | Move a fighter to any empty south-zone cell. |
| Ambush | 1 | All your fighters get +2 defense until your next turn. |
| IED | 1 | A fighter attacks an adjacent node at +2 power. |
| Uprising | 2 | Liberate up to 2 held nodes adjacent to your fighters. |
| Smuggle | 1 | Draw 2 cards. |

### Design note

Both decks mirror each other (deploy, mobility, combat spike, economy), but each side's version exploits its own topology: the Empire projects force along lines and pins cells from corners; the Resistance exploits the dual graph, appearing where the lines are not.

## 7. Winning

- **Imperial victory (immediate):** 25 or more nodes are held at any moment.
- **Insurgent victory:** the round counter passes 12 without Imperial victory. Time is on their side.

## 8. Strategy Sketches

- **Imperial:** spread rather than blob. A unit at a crossroads contests 4 cells; a dense cluster wastes coverage. Use Airlift to hop held nodes and skip dangerous corridors. Watch the clock: you must average ~2 new holds per turn.
- **Insurgent:** you don't need to win fights, you need to *tax* actions. Contest key junctions so holds never form, keep a liberate threat on old markers, and spend Ambush before a big imperial push. Trading a fighter for a turn of delay is usually good.

## 9. Physical Edition Notes

To build this as a physical board game: use a go-board-like 7×7 point grid, glass beads for imperial units on the intersections, and flat discs (go stones) for insurgents on the squares; a pair of d6 dice, two 18-card decks, and a handful of small indigo markers for held nodes. Everything needed is in this rulebook.

## 10. Variants

- **Short game:** 9 rounds, majority still 25.
- **Blitz:** 4 AP per turn.
- **Tension deck:** shuffle both decks together; on your turn draw from the common deck and discard cards of the wrong color (dead draws). Adds tempo luck.
- **Fatigue:** cards cost 1 extra AP after round 6.
