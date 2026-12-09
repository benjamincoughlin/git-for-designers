# Phase 3 — Capstone: Build & Ship a Minesweeper Clone

This is optional, and it's the payoff: instead of talking through Git/GitHub concepts, the learner does them for real, on a small React app with an actual visible UI. You (the agent) write the app's code — that's not the lesson. The learner drives every Git and GitHub action themselves, with you coaching.

Confirm they want to do this before starting — it takes real time (30–60+ minutes) and needs Node.js and a GitHub account.

## 0. Check prerequisites

- `node -v` — needs Node.js installed. If missing, tell the learner to install it from nodejs.org and stop here until they have; don't install runtime software for them unprompted.
- `git config user.name` / `git config user.email` — should already be set from earlier in the course. If not, walk them through setting it (this is a good moment to explain that Git attaches this name to every commit they make — it's *why* commit history shows who did what, tying back to Phase 1 concept 1).
- A GitHub account, logged in in their browser.

## 1. Create the repo (learner does this, not you)

Have the learner go to github.com and create a new **public** repo themselves — name it something like `minesweeper-practice`, and check "Add a README." This is deliberate: it's hands-on practice of Phase 2 concept 2, not something to shortcut by doing it for them via a CLI. Have them paste you the repo's clone URL when done.

## 2. Clone it and scaffold the app

Clone the URL they gave you into a local folder. Then scaffold a minimal Vite + React app in that folder (non-interactively):

```bash
npm create vite@latest . -- --template react
npm install
```

Then replace the generated `src/App.jsx` and `src/App.css` with the reference implementation below — a small, fully working Minesweeper (9×9 grid, 10 mines, click to reveal, right-click to flag, win/lose detection, restart button). Write these files verbatim; the point is a reliable starting point, not an exercise in your own React skills.

<details>
<summary>src/App.jsx</summary>

```jsx
import { useState } from 'react'
import './App.css'

const SIZE = 9
const MINES = 10

function createBoard() {
  const board = Array.from({ length: SIZE }, () =>
    Array.from({ length: SIZE }, () => ({
      isMine: false,
      isRevealed: false,
      isFlagged: false,
      adjacent: 0,
    }))
  )

  let placed = 0
  while (placed < MINES) {
    const r = Math.floor(Math.random() * SIZE)
    const c = Math.floor(Math.random() * SIZE)
    if (!board[r][c].isMine) {
      board[r][c].isMine = true
      placed++
    }
  }

  for (let r = 0; r < SIZE; r++) {
    for (let c = 0; c < SIZE; c++) {
      if (board[r][c].isMine) continue
      let count = 0
      for (let dr = -1; dr <= 1; dr++) {
        for (let dc = -1; dc <= 1; dc++) {
          if (dr === 0 && dc === 0) continue
          const nr = r + dr
          const nc = c + dc
          if (nr >= 0 && nr < SIZE && nc >= 0 && nc < SIZE && board[nr][nc].isMine) {
            count++
          }
        }
      }
      board[r][c].adjacent = count
    }
  }

  return board
}

function revealFrom(board, row, col) {
  const stack = [[row, col]]
  while (stack.length) {
    const [r, c] = stack.pop()
    const cell = board[r][c]
    if (cell.isRevealed || cell.isFlagged) continue
    cell.isRevealed = true
    if (cell.adjacent === 0 && !cell.isMine) {
      for (let dr = -1; dr <= 1; dr++) {
        for (let dc = -1; dc <= 1; dc++) {
          const nr = r + dr
          const nc = c + dc
          if (nr >= 0 && nr < SIZE && nc >= 0 && nc < SIZE && !(dr === 0 && dc === 0)) {
            stack.push([nr, nc])
          }
        }
      }
    }
  }
}

function checkWin(board) {
  return board.every((row) => row.every((cell) => cell.isMine || cell.isRevealed))
}

export default function App() {
  const [board, setBoard] = useState(createBoard)
  const [status, setStatus] = useState('playing') // 'playing' | 'won' | 'lost'

  function handleReveal(row, col) {
    if (status !== 'playing') return
    const cell = board[row][col]
    if (cell.isRevealed || cell.isFlagged) return

    const next = board.map((r) => r.map((c) => ({ ...c })))
    if (next[row][col].isMine) {
      next.forEach((r) => r.forEach((c) => { if (c.isMine) c.isRevealed = true }))
      setBoard(next)
      setStatus('lost')
      return
    }

    revealFrom(next, row, col)
    setBoard(next)
    if (checkWin(next)) setStatus('won')
  }

  function handleFlag(e, row, col) {
    e.preventDefault()
    if (status !== 'playing') return
    const cell = board[row][col]
    if (cell.isRevealed) return
    const next = board.map((r) => r.map((c) => ({ ...c })))
    next[row][col].isFlagged = !next[row][col].isFlagged
    setBoard(next)
  }

  function handleRestart() {
    setBoard(createBoard())
    setStatus('playing')
  }

  return (
    <div className="app">
      <h1>Minesweeper</h1>
      <p className="status">
        {status === 'playing' && 'Click to reveal, right-click to flag.'}
        {status === 'won' && 'You win! 🎉'}
        {status === 'lost' && 'Boom. You hit a mine.'}
      </p>
      <button onClick={handleRestart}>Restart</button>
      <div className="board">
        {board.map((row, r) => (
          <div className="row" key={r}>
            {row.map((cell, c) => (
              <button
                key={c}
                className={`cell ${cell.isRevealed ? 'revealed' : ''} ${cell.isMine && cell.isRevealed ? 'mine' : ''}`}
                onClick={() => handleReveal(r, c)}
                onContextMenu={(e) => handleFlag(e, r, c)}
              >
                {cell.isFlagged && !cell.isRevealed ? '🚩' : ''}
                {cell.isRevealed && cell.isMine ? '💣' : ''}
                {cell.isRevealed && !cell.isMine && cell.adjacent > 0 ? cell.adjacent : ''}
              </button>
            ))}
          </div>
        ))}
      </div>
    </div>
  )
}
```

</details>

<details>
<summary>src/App.css</summary>

```css
.app {
  font-family: system-ui, sans-serif;
  text-align: center;
  padding: 2rem;
}

.status {
  min-height: 1.5rem;
}

.board {
  display: inline-block;
  margin-top: 1rem;
}

.row {
  display: flex;
}

.cell {
  width: 28px;
  height: 28px;
  border: 1px solid #999;
  background: #ccc;
  font-size: 14px;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.cell.revealed {
  background: #eee;
  cursor: default;
}

.cell.mine {
  background: #f88;
}
```

</details>

Run `npm run dev` and have the learner open the local URL in their browser to confirm it actually works — a clickable, winnable/losable Minesweeper board. This is their project now.

## 3. First commit and push (the learner drives)

Everything so far exists only in their working directory. Walk them through staging, committing, and pushing it themselves — in GitHub Desktop if they have it open, or the terminal if not. Tie it explicitly back to Phase 1: this is the working-directory → staging → commit sequence, and the push is what makes it show up in the shared GitHub repo. Have them check the repo on github.com afterward and see their commit and files actually there.

## 4. Pick a feature ticket

Offer this menu and let the learner choose one (two, if they've got the energy) — not all four:

1. **Add flagging polish** — a mine counter at the top showing `mines remaining = total mines − flags placed`.
2. **Add difficulty levels** — buttons for Easy (9×9, 10 mines), Medium (16×16, 40 mines), Hard (16×30, 99 mines) that restart the board at that size.
3. **Add a win/lose overlay** — a more visible banner or modal on win/lose instead of just the status line, with a "Play again" button.
4. **Restyle the board** — recolor cells, add a nicer font, maybe a subtle animation on reveal. Lowest-stakes pick, good if they want a gentler first round.

For whichever they pick, run this full loop with them driving the Git/GitHub side while you handle the actual code:

1. **Create a branch** for the change (e.g. `add-mine-counter`) — their action, in Desktop or the terminal.
2. *(Optional but recommended once):* have them open a GitHub **issue** describing the change first, practicing Phase 2 concept 7.
3. **You write the code change**, explaining what you're doing in plain terms as you go, not a code walkthrough — this isn't a coding lesson.
4. **They stage and commit** it, writing their own commit message (nudge them if it's vague — this is Phase 1 concept 4 for real).
5. **They push the branch**, then **open a pull request** on GitHub themselves, writing a short PR description of what changed and why.
6. **They review their own diff** in the PR before merging — point out that on a real team, someone else would do this and might leave comments first.
7. **They merge the PR**, then pull the updated `main` back down locally.

If they picked a second ticket, repeat the loop — it should go faster the second time.

## 5. Merge conflict exercise (do this once, it's important)

Conflicts are the one Phase 1 concept that's hard to *feel* without hitting one for real. Engineer a real, harmless conflict:

1. On `main`, note one line that's easy to target — e.g. the `<h1>Minesweeper</h1>` heading text, or a color value in `App.css`.
2. Have the learner create a branch and change that exact line (e.g. retitle it "Mine Hunter").
3. You create a second branch from the same starting point and change that *same* line differently (e.g. "Bomb Squad").
4. Merge your branch into `main` first (you can do this part).
5. Have the learner try to merge their branch into `main` (via the PR, or `git pull` if working locally) — it will conflict.
6. Walk them through resolving it: show them what the conflict markers or GitHub's conflict editor actually look like, have them pick or combine the final text themselves, then complete the commit that resolves it.

Afterward, ask them in their own words what just happened — a light, ungraded check that the concept landed now that they've lived it, not just heard it in Phase 1.

## 6. Wrap up the capstone

They now have a real repo with real commits, a merged PR or two, and a resolved conflict — all visible in their GitHub history. Mention, as an optional stretch and not a requirement, that the app could be deployed for free (Vercel or GitHub Pages) to get a shareable link, but don't build that out unless they specifically want to keep going.

Hand off to the wrap-up in [SKILL.md](SKILL.md).
