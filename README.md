# Fly & Shop 🛍️ — English mini-games (A1–A2)

Eight short games about air travel and shopping. Play them in any order and
collect three stars — 3★ is a perfect game!

**https://profemanu1999-prog.github.io/fly-shop/**

## The games

| # | Game | Objective | Mechanic |
| - | ---- | --------- | -------- |
| 1 | ✈️ Air Travel Words | Air travel vocabulary | Matching |
| 2 | 🛍️ The Shopping Bag | Shopping vocabulary | Word sort |
| 3 | 🤔 Fix the Mix-Up | Managing misunderstandings | Quiz |
| 4 | 💭 I Want / I'd Like | Wants and preferences | Quiz |
| 5 | ❓ Question Time | who / what / when / where / why / how | Quiz |
| 6 | 🔤 Spell Your Name | Spelling names | Listen & type |
| 7 | 🧱 Build the Sentence | Simple statement structures | Word order |
| 8 | 📢 The Announcement | Key information in short audio | Audio quiz |

Direct links: `…/fly-shop/#6` starts Game 6, and so on (`#1`–`#8`) — handy for
assigning one game per group.

**Progress tracking:** finished games get a green ✓ on the hub, saved in the
browser (it survives reloading). Each end screen shows how many games are
left; completing all eight shows a **congratulations** message. A small
"↺ Reset progress" link clears everything (with a confirmation).

**Answers stay on completed games:** tap a ✓ game on the hub (or "📖 Review
the answers" on the end screen) to see all the correct answers marked —
"Play again" restarts the game for a better score.

A1–A2 difficulty: 3 options per question, short sentences, **slow speech**
(rate 0.75), emoji support, no timers. Quizzes use a mastery rule — wrong
picks are marked ✗, stay eliminated, and come back in a retry round until
answered correctly. The listening games use the browser's built-in
text-to-speech; without speech voices the audio is shown as text instead.

## Competition mode 🏁

**Students:** `competition.html` — teams register their name and members,
wait in a **waiting room**, and can only start when the teacher activates
the start code. A live timer runs across all eight games (it survives a
page refresh). Each team's final screen shows the total time and the
number of perfect games to report to the teacher.

**Teacher:** `teacher.html` —

1. **Start control** — click "Activate the start code" and write the code
   on the board (it changes every day; students' devices accept it with a
   ±1 day tolerance).
2. **Final scores** — when all groups finish, enter each team's total time
   (mm:ss) and perfect games (0–8). The panel ranks the teams: time
   points from N (fastest) down to 1 (slowest), ties share points, plus
   **4 points per perfect game**, and announces the winner.

## Edit the content

Open `index.html` and find the two marked blocks near the top of the script:

- `CONFIG` — title, level, pacing, speech rate.
- `GAMES` — the eight games. Copy a game block for a new one; the hub and
  direct links update automatically.

## Publish updates

The folder is already live via GitHub Pages — updates are one push:

```sh
git add .
git commit -m "Update games"
git push
```

Pages rebuilds automatically (usually within a minute or two).
