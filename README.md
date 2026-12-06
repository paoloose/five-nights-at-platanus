# 🎮 Five nights at Platanus

My game submission for the [Platanus Hack 26: Santiago](https://hack.platan.us/26-cl) (20-22 November).

La hackathon terminó y los ganadores vuelan a San Francisco. Tú cuidas el edificio hasta que vuelvan... pero no todos se fueron a casa.

![alt text](assets/menu.png)

![alt text](assets/gameplay.png)

![alt text](assets/gameplay-1.png)

![alt text](assets/gameplay-2.png)

---

## Play the game

Five night at Platanus is live at the Platanus Chile 26 page:

<https://hack.platan.us/26/arcade/five-nights-at-platanus>

Our you can play it locally

```bash
npm install
npm run dev
```

This starts a server at `http://localhost:3001`.

---

## 📋 Restrictions

### Size Limit

- ✅ **Maximum 50KB after minification**
- The game code is automatically minified - focus on writing good code

### Code Restrictions

- ✅ **Pure vanilla JavaScript only** - No `import` or `require` statements
- ✅ **No external URLs** - No `http://`, `https://`, or `//` (except `data:` URIs for base64)
- ✅ **No network calls** - No `fetch`, `XMLHttpRequest`, or similar APIs
- ✅ **Sandboxed environment** - Game runs in an iframe with no internet access
- ✅ **No direct browser storage required** - `/26/arcade` exposes a parent bridge so you can persist JSON without `allow-same-origin`

### What You CAN Use

- ✅ **Phaser 3** (v3.87.0) - Loaded externally via CDN (not counted in size limit)
- ✅ **Base64-encoded images** - Using `data:` URIs
- ✅ **Procedurally generated graphics** - Using Phaser's Graphics API
- ✅ **Generated audio tones** - Using Phaser's Web Audio API
- ✅ **Canvas-based rendering and effects**

---

## 🕹️ Controls

## Arcade Button Mapping

The arcade cabinet sends specific key codes when buttons are pressed:

**Player 1:**

- **Joystick**: `P1_U`, `P1_D`, `P1_L`, `P1_R` (Up, Down, Left, Right)
- **Action Buttons**: `P1_1`, `P1_2`, `P1_3` (top row) / `P1_4`, `P1_5`, `P1_6` (bottom row)
- **Start**: `START1`

**Player 2:**

- **Joystick**: `P2_U`, `P2_D`, `P2_L`, `P2_R`
- **Action Buttons**: `P2_1`, `P2_2`, `P2_3` / `P2_4`, `P2_5`, `P2_6`
- **Start**: `START2`

By default:

- Player 1 uses **WASD** (joystick) and **U/I/O/J/K/L** (action buttons)
- Player 2 uses **Arrow Keys** (joystick) and **R/T/Y/F/G/H** (action buttons)
