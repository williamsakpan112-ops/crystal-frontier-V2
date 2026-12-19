# Crystal Frontier

Phaser 3 + Vite match-3 game (5 kingdoms, 40 levels).

## This archive is a patch set

This zip contains only the files touched by the QA audit and bug-fix pass.
Copy them over your existing project (same paths) and commit:

| File | Change |
|------|--------|
| `src/systems/BoardManager.js` | Shuffle fallback now guarantees a valid move and never wipes obstacles; new `repairIntegrity()` |
| `src/systems/SoundManager.js` | Pending world music flushed on audio unlock |
| `src/scenes/GameScene.js` | Crystal Swap special combos + spirit rescue, Hammer/Pulse dead-board and timeout checks, animated world shifts (no stale sprite refs), integrity failures repaired instead of regenerating the board |
| `src/ui/HUD.js` | `wordWrap` for multi-objective levels |
| `src/ui/SceneTransition.js` | `fadeIn()` resets transition lock |
| `src/ui/UITheme.js` | Competing hover tweens killed |
| `tests/audit_fixes.test.js` | Regression tests (shuffle fallback, repair, transition, audio) |
| `package.json` | `npm test` runs the audit tests; `npm run test:all` runs the whole suite |

The rest of the project (`src/data`, other systems and scenes, `index.html`, `vite.config.js`, the other tests) is not included.

## Commands

```bash
npm install
npm test
npm run test:all   # needs the full test suite in tests/
npm run build
npm run dev -- --host
```

## Follow-up fixes beyond the original audit

- `shuffleBoard()` fallback really injects a valid adjacent swap (pattern T T U T) when the re-roll leaves none.
- `GameScene` no longer calls `generateBoard()` on integrity failure; it calls `BoardManager.repairIntegrity()` (falls back to regeneration only if repair fails).
- `animateWorldShifts()` clears vacated grid slots before placing shifted sprites.

Nothing here has been run in a browser. Test on desktop and a real mobile browser before release.
