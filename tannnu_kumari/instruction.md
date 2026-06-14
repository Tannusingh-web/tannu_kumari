#Online Time Travel Puzzle Lab Website

**Category:** Web Development

---

## Context

ChronoQuest Games is building a browser-based time travel puzzle game where players explore a secret laboratory, switch between past and future versions of each room, find visual differences, collect items, solve puzzles, unlock time doors, and repair a fractured timeline before reaching the final completion screen. The game runs entirely in the browser with no installation required. The target audience is puzzle and exploration game players aged 14 and above who play on desktop or laptop browsers.

This milestone covers the complete working game website, including all screens, timeline switching logic, inventory system, timeline stability meter, move counter, timer, scoring system, and sample content for six lab rooms with both past and future versions. The deliverable is a locally runnable demo that requires no cloud hosting or external database.

---

## Project Information

| Field | Details |
|---|---|
| Project ID | 
| Category | Web Development |
| Project Type | Browser-Based Time Travel Puzzle Game Website |
| Client / Brand | ChronoQuest Games |
| Platform / Medium | Browser (Chrome, Edge, Firefox, Safari -- latest versions) |
| Deliverable Type | Source code + README + local demo |
| Primary Goal | A fully playable time travel puzzle lab game that runs locally in a browser using React, TypeScript, Node.js, and JSON file storage |

---

## Main Goal

Deliver a complete, locally runnable browser-based time travel puzzle game website with all screens, gameplay systems, and sample content working end to end.

1. Complete React + TypeScript frontend with all 10 required screens and components
2. Node.js + Express backend serving JSON file data
3. Six lab rooms each with a past version and a future version, totalling 12 room states
4. Ten sample puzzles across two puzzle types (object change and time door)
5. Working local demo confirmed runnable from a single README command sequence

---

## About ChronoQuest Games

ChronoQuest Games is an indie game studio focused on browser-based puzzle and exploration experiences. The studio has no existing brand guidelines, logo, or colour palette for this project.

**Brand tone:** Curious, tense, science-tinged
**Brand line / tagline:** None specified

---

## Requirements

Build a complete browser-based time travel puzzle lab game website. All gameplay logic runs on the frontend. The backend serves only JSON data files.

### Core Screens

1. **Landing Page** -- displays the game title, a brief tagline, and a Start Game button.
2. **Story Intro Screen** -- displays the opening narrative establishing why the lab is broken and what the player must repair. Includes a Begin Mission button that starts the game timer and move counter.
3. **Lab Map Screen** -- displays all six lab rooms as labelled tiles. Locked rooms show a lock icon and are not clickable. Unlocked rooms are clickable and navigate to that room. Each tile indicates whether the room has been visited and whether its puzzle has been solved.
4. **Room View Screen (Past / Future toggle)** -- the primary gameplay screen for each room. Displays the room name, its current timeline view (past or future), a list of interactive objects in the current view, a collectible item slot, a story fragment, and a Toggle Timeline button that switches the view between past and future. Both the past view and the future view of the same room are accessible from this single screen via the toggle. The room also shows a button to open its associated puzzle.
5. **Object Change Puzzle Screen** -- a puzzle screen where the player is shown the past view and future view of a room side by side and must identify a set number of changed objects between the two views. The player clicks on changed objects to mark them. When the correct number of changes is identified, the puzzle is marked as solved.
6. **Time Door Puzzle Screen** -- a puzzle screen where the player must enter a code, a word, or a sequence derived from clues found in the room's past and future views. The player types or selects a solution and submits it. A correct submission marks the puzzle as solved.
7. **Inventory Bar** -- a persistent horizontal bar visible at the bottom of all room screens and puzzle screens. It displays the name and icon label of each collected item. Items are collected by clicking the collectible item slot in a room view. The inventory bar updates immediately when a new item is collected.
8. **Timeline Stability Meter** -- a persistent visual indicator visible on all room and puzzle screens. It displays a percentage value from 0 to 100 representing the current state of timeline repair. The meter starts at 0 percent and increases by a fixed amount each time a puzzle is solved. When all ten puzzles are solved, the meter reaches 100 percent.
9. **Final Repair Screen** -- accessible only when the timeline stability meter reaches 100 percent. Displays a completion message, total time elapsed, total moves used, total items collected, and a Finalise Repair button.
10. **Result Screen** -- shown after the player clicks Finalise Repair on the Final Repair Screen. Displays the outcome (timeline repaired), the final score, time elapsed, moves used, and a Play Again button that resets all game state and returns to the Landing Page.

### Gameplay Logic

- The game starts with Room 01 (Lab Entrance) unlocked. All other rooms are locked at the start.
- Each room unlocks when its specified unlock condition is met. Unlock conditions are defined in the room data (see `resources/sample_rooms.json`).
- Each room has a past version and a future version. Both versions are defined in the room data. Toggling the timeline switches the displayed objects, item slot, and story fragment for that room.
- Each room contains interactive objects in each timeline view. Clicking an object displays its description text.
- Each room has one collectible item available in one of its two views (past or future). Clicking the collectible item slot adds the item to the inventory bar. The same item cannot be collected twice.
- The inventory bar persists across all room and puzzle screens. Items collected are never removed during a single game session.
- The timeline stability meter starts at 0 percent. Each solved puzzle increases the meter by 10 percent (10 puzzles x 10 percent = 100 percent total).
- A move counter increments by 1 each time the player navigates to a new room or toggles the timeline within a room. The move counter is visible on the Lab Map Screen and the Final Repair Screen.
- A game timer starts when the player clicks Begin Mission on the Story Intro Screen. The timer counts upward and stops when the player clicks Finalise Repair. There is no time limit. The elapsed time is displayed on the Final Repair Screen and Result Screen.
- The Final Repair Screen becomes accessible only when the timeline stability meter reaches exactly 100 percent.
- The final score is calculated as: `base score (2000) - (moves used x 5) + (items collected x 50)`.

### Puzzle Types

All ten puzzles must be one of two types:

- **Object change puzzle** -- the player identifies a specified number of visual or textual differences between the past and future views of a room. The puzzle defines how many changes exist and what those changes are. The player clicks the changed object labels to mark them. When the correct objects are marked, the puzzle is solved.
- **Time door puzzle** -- the player enters a code, a word, or a sequence derived from clues present in the room's past and future object descriptions. The player types or selects the answer and submits it. The puzzle defines the correct solution.

The ten puzzles must include at least five object change puzzles and at least four time door puzzles. The remaining puzzle may be either type.

### Inventory System

- Items are stored in a client-side state array throughout the session.
- Each item has an `id`, `name`, `description`, `roomId`, and `timelineView` (the view -- past or future -- in which it appears).
- The inventory bar renders all collected items as labelled slots.
- An item cannot be removed from the inventory during a game session.
- Clicking an already-collected item slot has no effect and does not duplicate the item.

### Timeline Stability Meter

- The meter is a numeric percentage displayed as both a number and a visual bar.
- It starts at 0 percent at game start.
- Each successfully solved puzzle adds exactly 10 percent.
- The meter cannot exceed 100 percent.
- The Final Repair Screen link or button remains hidden or disabled until the meter reads 100 percent.

### Scoring

- Base score: 2000 points.
- Each move used: minus 5 points.
- Each item collected: plus 50 points.
- Minimum score is 0. Score cannot go negative.
- The final score is shown on the Result Screen and is calculated only once when Finalise Repair is clicked.

---

## Technical Requirements

- **Frontend framework:** React 18 or higher with TypeScript
- **Backend framework:** Node.js 18 or higher with Express
- **Storage:** JSON files only. No database, no SQLite, no external storage service.
- **Browser support:** Chrome, Edge, Firefox, Safari -- latest stable versions
- **Responsive target:** Desktop and laptop screens at 1280px wide and above. Mobile support is not required for this milestone.
- **State management:** React Context API or React state. No Redux, Zustand, or MobX required.
- **Routing:** React Router v6 or higher
- **Code quality:** No TypeScript `any` types in any `.ts` or `.tsx` file. Components must be in separate files. All exported functions must have JSDoc comments.

### Allowed Tech Stack

1. React 18 or higher with TypeScript
2. Node.js 18 or higher with Express
3. React Router v6 or higher
4. JSON files for all game data
5. CSS Modules or plain CSS for all styling

### Not Allowed

- Databases of any kind (PostgreSQL, MongoDB, SQLite, Firebase, etc.)
- Authentication, login, or user accounts
- Third-party game engines (Phaser, Unity WebGL, PixiJS, etc.)
- CSS frameworks (Bootstrap, Tailwind, Material UI, Chakra UI, etc.)
- Payment systems or external APIs
- Sound effects or background music for this milestone

---

## Reference Materials

| Asset | File / URL |
|---|---|
| Lab map wireframe | `data/lab_map_wireframe.png` |
| Timeline toggle flow diagram | `data/timeline_switch_layout.png` |
| Inventory bar mockup | `data/inventory_bar_mockup.png` |
| Puzzle screen layout mockup | `data/puzzle_screen_layout.png` |
| Timeline stability meter | `data/timeline_stability_meter.png` |
| Final completion screen | `data/final_completion_screen.png` |

**How to use these references:**
- `lab_map_wireframe.png` -- Use this for the layout, tile arrangement, and labelling of the Lab Map Screen. The room positions shown must be followed.
- `timeline_switch_layout.png` -- Use this to understand how the Toggle Timeline button switches the room view and what data changes between views. Implement the toggle logic to match this flow exactly.
- `inventory_bar_mockup.png` -- Use this for the structural layout of the Inventory Bar. It shows item slot size, order, and label placement. Exact pixel sizing may vary; the layout pattern must be followed.
- `puzzle_screen_layout.png` -- Use this for the structural arrangement of both puzzle types. Object change puzzles and time door puzzles each have a defined layout in this mockup; apply both layouts consistently.
- `timeline_stability_meter.png` -- Use as the reference for timeline stability meter behavior and repair unlock flow.
- `final_completion_screen.png` -- Use as the reference for final repair, result, scoring, and replay screens.

---

## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | Complete frontend source code | React + TypeScript | All 10 screens, routing, state, timer, move counter, scoring |
| 2 | Complete backend source code | Node.js + Express | JSON file serving, API routes for rooms, puzzles, inventory |
| 3 | README.md | `.md` | Local setup guide, run commands, gameplay instructions, folder structure |
| 4 | Sample room data | `resources/sample_rooms.json` | Six rooms, each with past and future view data |
| 5 | Sample puzzle data | `resources/sample_puzzles.json` | Ten puzzles across both types |
| 6 | Sample inventory data | `resources/sample_inventory.json` | All collectible items with roomId and timelineView |
| 7 | Environment file | `environment/.env.example` | All required environment variables with placeholder values |
| 8 | Working local demo | Runnable via README commands | Confirmed working in Chrome latest |

### File Naming Convention

All source files must follow this pattern:

```
PascalCase for React components:  LabMap.tsx, RoomView.tsx, ObjectChangePuzzle.tsx
camelCase for utilities:          scoreCalculator.ts, moveCounter.ts, timelineToggle.ts
kebab-case for CSS files:         lab-map.css, room-view.css, inventory-bar.css
UPPER_SNAKE_CASE for constants:   GAME_CONFIG.ts, PUZZLE_TYPES.ts
snake_case for data files:        sample_rooms.json, sample_puzzles.json
```

Rules:
- No spaces in any file name
- No version suffixes on source files
- Data files always use snake_case with a `.json` extension

### Folder Structure

```
chronoquest/
  client/
    src/
      components/
        LandingPage.tsx
        StoryIntro.tsx
        LabMap.tsx
        RoomView.tsx
        ObjectChangePuzzle.tsx
        TimeDoorPuzzle.tsx
        InventoryBar.tsx
        TimelineStabilityMeter.tsx
        FinalRepairScreen.tsx
        ResultScreen.tsx
      types/
        room.ts
        puzzle.ts
        inventory.ts
        gameState.ts
      utils/
        scoreCalculator.ts
        moveCounter.ts
        timelineToggle.ts
      constants/
        GAME_CONFIG.ts
      App.tsx
      main.tsx
    public/
  server/
    src/
      routes/
        rooms.ts
        puzzles.ts
        inventory.ts
      data/
        rooms.json
        puzzles.json
        inventory.json
      index.ts
  data/
    lab_map_wireframe.png
    timeline_toggle_flow.png
    inventory_bar_mockup.png
    puzzle_screen_layout.png
  resources/
    sample_rooms.json
    sample_puzzles.json
    sample_inventory.json
    story_script.pdf
    ui_text_reference.pdf
  environment/
    .env.example
  README.md
```

---

## Scope Boundaries

### DO
- Build all 10 screens as defined in the Requirements section
- Implement both past and future views for all six rooms using the Toggle Timeline button
- Use the six rooms and ten puzzles exactly as specified in `resources/sample_rooms.json` and `resources/sample_puzzles.json`
- Implement the timeline stability meter starting at 0 percent and increasing by 10 percent per solved puzzle
- Implement the move counter incrementing on room navigation and timeline toggle
- Implement the game timer counting upward from zero, starting at Begin Mission
- Implement the scoring formula exactly as specified
- Implement the inventory bar persisting across all room and puzzle screens
- Serve all game data from Node.js + Express via JSON files
- Write TypeScript with no `any` types
- Add JSDoc comments to all exported functions

### DO NOT
- Build multiplayer or co-op features
- Add authentication or user accounts
- Connect to any external database
- Add sound effects or background music
- Build mobile-responsive layouts
- Use any CSS framework
- Add animations beyond basic CSS transitions
- Substitute the sample room or puzzle data with different content
- Implement a time limit or failure state (the game has no lose condition in this milestone)

---

## Tool Requirements

- **Required:** Node.js 18 or higher, npm 9 or higher
- **Required:** A modern code editor (VS Code recommended)
- **Acceptable:** Any terminal on Windows, macOS, or Linux
- **Forbidden:** Paid npm packages, proprietary game SDKs, cloud-only deployment tools

---

## Quality Control / Pre-Submission Checklist

Before submitting, confirm all of the following:

1. [ ] `npm install` followed by `npm run dev` starts both client and server without errors.
2. [ ] All 10 screens render without console errors in Chrome latest.
3. [ ] The Toggle Timeline button switches between the past and future views of each room and updates all displayed content.
4. [ ] All six rooms load their correct data from the backend API.
5. [ ] Both puzzle types (object change and time door) render correctly and validate answers.
6. [ ] The inventory bar updates immediately when a collectible item is clicked.
7. [ ] The timeline stability meter increases by exactly 10 percent for each solved puzzle.
8. [ ] The Final Repair Screen is inaccessible until the meter reads 100 percent.
9. [ ] The game timer starts on Begin Mission and stops on Finalise Repair.
10. [ ] The move counter increments on room navigation and timeline toggle.
11. [ ] The scoring formula produces correct results across varying move counts and item counts.
12. [ ] No TypeScript `any` type appears in any file.
13. [ ] The `environment/.env.example` file contains all required variables.
14. [ ] The README contains a Local Setup section, a Gameplay Instructions section, and a Folder Structure section.
15. [ ] All files follow the naming convention defined in this document.

---

## Acceptance Checklist

1. [ ] The project starts with `npm install` and `npm run dev` and opens in a browser at localhost without steps beyond those.
2. [ ] The Landing Page renders the game title, tagline, and a Start Game button.
3. [ ] The Story Intro Screen renders the opening narrative and a Begin Mission button that starts the game timer and move counter.
4. [ ] The Lab Map Screen renders all six room tiles. Five tiles show a lock icon and are not clickable at game start.
5. [ ] Room 01 (Lab Entrance) is accessible from game start and displays its room name, past view objects, collectible item slot, and story fragment.
6. [ ] The Toggle Timeline button on a Room View Screen switches the displayed objects, collectible item slot, and story fragment between the past version and the future version of that room.
7. [ ] Clicking an interactive object in a room view displays its description text.
8. [ ] Clicking the collectible item slot in a room view adds that item to the inventory bar and the item appears in the bar immediately.
9. [ ] Collecting the same item a second time does not duplicate it in the inventory bar.
10. [ ] An Object Change Puzzle Screen displays the past view objects and future view objects of the room and allows the player to click changed objects to mark them.
11. [ ] Marking the correct set of changed objects in an object change puzzle marks the puzzle as solved.
12. [ ] Marking incorrect objects in an object change puzzle does not mark the puzzle as solved and displays an error message.
13. [ ] A Time Door Puzzle Screen displays a prompt and an input area for the player to enter the solution.
14. [ ] Submitting the correct answer to a time door puzzle marks the puzzle as solved.
15. [ ] Submitting an incorrect answer to a time door puzzle does not mark it as solved and displays an error message.
16. [ ] Each solved puzzle increases the timeline stability meter by exactly 10 percent.
17. [ ] The timeline stability meter is visible on all room and puzzle screens and displays the correct current percentage.
18. [ ] A room unlocks on the Lab Map Screen when its unlock condition is met.
19. [ ] The Final Repair Screen is hidden or disabled until the timeline stability meter reaches 100 percent.
20. [ ] The Final Repair Screen displays total time elapsed, total moves used, total items collected, and a Finalise Repair button.
21. [ ] Clicking Finalise Repair navigates to the Result Screen.
22. [ ] The Result Screen displays the outcome (timeline repaired), the final score, time elapsed, moves used, and a Play Again button.
23. [ ] The Play Again button resets all game state and returns to the Landing Page.
24. [ ] The move counter increments by 1 on each room navigation and by 1 on each timeline toggle.
25. [ ] The scoring formula `2000 - (moves used x 5) + (items collected x 50)` produces the correct result and is displayed on the Result Screen.
26. [ ] All six rooms are present in the backend API response with the fields: id, name, pastView, futureView, collectibleItem, puzzle, and unlockCondition.
27. [ ] All ten puzzles are present in the backend API response with the fields: id, name, type, description, solution, and relatedRoom.
28. [ ] The ten puzzles include at least five of type objectChange and at least four of type timeDoor.
29. [ ] No TypeScript `any` type appears in any `.ts` or `.tsx` file.
30. [ ] The `environment/.env.example` file is present and contains at minimum PORT and CLIENT_URL.
31. [ ] The README contains a Local Setup section, a Gameplay Instructions section, and a Folder Structure section.
32. [ ] All source files follow the naming convention defined in the File Naming Convention section.
33. [ ] No console errors or unhandled promise rejections appear during a full playthrough from Landing Page to Result Screen.

---

## Evaluation Criteria

- All 10 screens render and are reachable through normal gameplay navigation
- The Toggle Timeline button correctly switches between past and future room view data for all six rooms
- All ten puzzles validate solutions correctly against the answers in `resources/sample_puzzles.json`
- The timeline stability meter increments by exactly 10 percent per solved puzzle and reaches 100 percent after all ten puzzles are solved
- The move counter increments on room navigation and on timeline toggles
- The game timer counts upward from zero and stops at Finalise Repair
- The scoring formula is implemented exactly as specified and the score cannot go below zero
- TypeScript is used throughout with no `any` types
- The README enables a first-time reader to run the project locally with no prior knowledge of the codebase

---

## Final Goal

The completed submission is a locally runnable browser-based time travel puzzle game where a player can open a terminal, run the setup commands from the README, open a browser, and play through the full experience from the Landing Page to the Result Screen. All six rooms with past and future views, ten puzzles across two types, inventory collection, timeline stability tracking, move counting, game timer, and score calculation work correctly and consistently. The game concludes when the player clicks Finalise Repair after reaching 100 percent timeline stability, and the final score is displayed accurately on the Result Screen.
