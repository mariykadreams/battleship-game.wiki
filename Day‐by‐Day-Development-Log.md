# Battleship Game Development Log: November 27 - December 5

> **Note:** For detailed technical architecture documentation, see [architecture](https://github.com/mariykadreams/battleship-game/wiki/Battleship-Game-Architecture-Documentation)

This log documents the day-by-day development journey, challenges encountered, solutions found, and lessons learned while building the Battleship game.

---

## Day 1 - November 27: Use Case & Planning 🎯

Today's focus was on understanding the core game requirements and mapping out the **Gameplay Workflow**. I consulted similar projects online to ensure I was considering all necessary features from the outset.

### Requirements Defined

**Basic Game Flow:**

1. Player opens the Battleship game in a browser.

2. Game displays a **10×10 grid** for both Player 1 and Player 2.

3. Each player manually places their ships (sizes: **5, 4, 3, 3, and 2**) on their board.

4. Player clicks the **Start button** to begin the game.

5. **Turn-based gameplay:**
   * Current player selects a cell on the opponent's grid to attack.
   * Game checks if the attack is a **hit or miss**.
   * Both players' boards update with hits/misses.
   * Board visibility changes when switching players to hide the opponent's board.

6. Game continues until all ships of one player are sunk.

7. A **Win message** displays for the winning player.
<img width="300" height="500" alt="image" src="https://github.com/user-attachments/assets/32122d57-d37e-4eeb-8390-489c0c89524e" />

---

## Days 2-4 - November 28-30: Backend Implementation ⚙️

These three days were dedicated to building the backend structure and implementing the core game logic. This phase involved creating the first implementations of all core features.

### What Was Accomplished

* ✅ Complete backend structure
* ✅ Ship placement functionality
* ✅ Attack mechanics
* ✅ Game state tracking

### Challenges & Solutions

| Challenge | Approach / Solution |
| :--- | :--- |
| Determining the optimal code structure | Used the use case diagram as the foundation and spent time architecting before coding. |

**Current Status:** The API is functional but needs refactoring for better readability and maintainability.

**Problems Encountered:**

- **Project structure decisions:** Initially confused about whether to use minimal APIs or controllers - chose controllers for better structure. Had to research the latest .NET 8.0 features and best practices. Struggled with project references between the API and Test projects initially.

- **Coordinate validation confusion:** Initially wasn't sure if coordinates should be 0-based or 1-based. Decided on 0-based internally, but this caused some confusion later when mapping from the frontend.

- **Game state management:** Struggled with how to track whose turn it is and when the game should start.

- **The overlapping ships bug:** Initially, my validation wasn't catching all overlap cases. Ships placed diagonally adjacent weren't being checked properly. Fixed by using a `HashSet<Coordinate>` to track all occupied coordinates.

- **Orientation calculation errors:** Had bugs in calculating ship coordinates for vertical vs horizontal orientations. The offset logic was tricky - spent hours debugging why ships were appearing in wrong positions. The calculation for vertical ships needed to increment the row, while horizontal ships needed to increment the column.

- **Fleet validation complexity:** Ensuring the fleet matches exactly `[5, 4, 3, 3, 2]` required careful ordering and comparison logic. Had to sort both arrays before comparing to ensure they match regardless of order.

**Code that caused issues:**

```csharp
// Initial buggy version - didn't handle all edge cases
foreach (var placement in placementList)
{
    var coordinates = CalculateCoordinates(placement);
    // Missing validation for overlaps and boundaries!
    _ships.Add(new Ship(placement.Size, coordinates));
}
```

**Solution:**

```csharp
var occupied = new HashSet<Coordinate>();
foreach (var placement in placementList)
{
    var coordinates = CalculateCoordinates(placement).ToList();
    foreach (var coordinate in coordinates)
    {
        if (!coordinate.IsValid())
            throw new InvalidOperationException($"Coordinate {coordinate} is outside the board.");
        if (!occupied.Add(coordinate))
            throw new InvalidOperationException($"Coordinate {coordinate} is already occupied by another ship.");
    }
    _ships.Add(new Ship(placement.Size, coordinates));
}
```

**Key Decisions:**

- Used `sealed` classes for models to prevent inheritance where not needed
- Chose `ConcurrentDictionary` for game storage (in-memory) - simple but effective for MVP
- Decided on a service-based architecture with dependency injection
- Used `HashSet<Coordinate>` for tracking hits, misses, and occupied coordinates (O(1) lookup)
- Made `Coordinate` a record struct for immutability and performance
- Used `IReadOnlyCollection` for public properties to prevent external modification

**Takeaway:** Starting with solid domain modeling is crucial. The validation logic for ship placement was deceptively complex - edge cases will always bite you if you don't think them through carefully. Spending time on the data structures upfront saved debugging time later, but the ship placement validation took way longer than expected!

---

## Attack Logic & Turn Management ⚔️

**Goal:** Implement attack resolution and turn-based gameplay

**What I Did:**

- Created `ResolveAttack` method in `Board` class
- Implemented hit/miss detection
- Added logic to track when ships are sunk
- Built turn management system in `GameState`
- Created `AttackResult` to return comprehensive attack information

**Problems Encountered:**

- Had to ensure players can't attack the same coordinate twice. Used `HashSet<Coordinate>` for hits and misses.

- Initially, turns weren't switching correctly after misses. The logic was: if hit, same player continues; if miss, switch turns. But I had it backwards!

-  Determining when a ship is sunk required tracking hits per ship. Had to iterate through all ships to check if any occupy the target coordinate.

-  Needed to check if all ships are sunk after each attack, but this check was happening before the attack was registered.

**The turn management bug:**

```csharp
// WRONG - was switching turns on hit instead of miss
if (outcome.IsHit)
{
    game.CurrentPlayerId = defender.Id; // BUG!
}
```

**Corrected version:**

```csharp
if (defender.Board.AllShipsSunk)
{
    game.MarkWinner(attacker.Id);
}
else
{
    // Only switch turns if it wasn't a winning hit
    game.CurrentPlayerId = defender.Id; // Switch after miss
}
```

Wait, that's still not right! The actual logic should be: if it's a hit, attacker continues; if it's a miss, switch to defender. But in Battleship, you switch turns after EVERY attack (hit or miss). Let me check the actual implementation...

Actually, looking at the code, I see the turn switches after every attack unless the game ends. This was a design decision that took some thought.

**Takeaway:** Game rules need to be crystal clear before implementing. I had to re-read the Battleship rules multiple times to get turn management right.

---

## API Design & Error Handling 🎨

**Goal:** Create clean, RESTful API endpoints with proper error handling

**What I Did:**

- Designed RESTful endpoints: `POST /api/games`, `GET /api/games/{id}`, `POST /api/games/{id}/ships`, etc.
- Created DTOs for requests and responses
- Implemented comprehensive error handling with meaningful messages
- Added validation in controllers before calling service methods

**Problems Encountered:**

- Initially, error messages were too generic ("Invalid operation"). Had to make them more descriptive for debugging.
- Created a `GameMappers` class to convert between domain models and DTOs. This separation was important but added complexity.
- Had to decide how to handle null request bodies, null player IDs, etc. Added null checks and default values.

**Example of improved error handling:**

```csharp
// Before: Generic error
throw new InvalidOperationException("Invalid operation.");

// After: Descriptive error with context
var expected = game.CurrentPlayerId ?? "(null)";
var actual = playerId ?? "(null)";
throw new InvalidOperationException(
    $"It is not this player's turn. ExpectedCurrent='{expected}', IncomingPlayer='{actual}', GameId='{game.Id}'");
```

**The mapping challenge:**

Had to create mappers for every model conversion:
- `GameState` → `GameStateResponse`
- `PlayerView` → `PlayerViewResponse`
- `AttackResult` → `AttackResponse`
- etc.

---

## Days 5-9 - December 1-5: Frontend Implementation 💻

These days were focused on building the frontend interface for the Battleship game. This phase turned out to be one of the most challenging parts of the project, requiring careful attention to state management, component architecture, and user experience design.

### Technology Choices

I chose **React 18** with **TypeScript** for the frontend, using **Vite** as the build tool. For styling, I went with **Tailwind CSS** - initially out of curiosity since I was just learning it, but it turned out to be perfect for this grid-based game. I also integrated **SweetAlert2** for user notifications.

### Game Phase Management Challenge

One of the first decisions was implementing a phase-based system to manage the game flow: names → placement-player1 → placement-player2 → playing. Managing these transitions required careful state synchronization. I had to ensure that after each API call, the game state was refreshed from the backend before making decisions about phase transitions. This prevented race conditions where the frontend thought it was in one phase while the backend had already moved forward.

### 🐞 Early Challenges

The frontend development began with several integration issues that required careful debugging. One of the first problems I encountered was incorrect player identification—my `currentPlayer` and `playerId` values were being sent incorrectly from the frontend to the backend, which caused the wrong player to be identified as the attacker. This led to confusing game states where attacks were attributed to the wrong player.

**The Player ID Bug:** The issue stemmed from how I was tracking the current player. Initially, I was using the `currentPlayerId` from the game state, but this represents whose turn it is, not necessarily which player is viewing the interface. I had to maintain a separate `playerId` prop that gets passed down through components, representing the actual player viewing the game. This distinction became crucial when implementing the player view logic.

Another challenge was managing the game state synchronization between the frontend and backend. The frontend needed to poll the API regularly to get updates, but I had to be careful not to create race conditions or display stale data. Additionally, handling the visual feedback for hits, misses, and ship placements required careful state management to ensure the UI accurately reflected the game's current state.

**Polling Strategy:** I implemented a polling mechanism that refreshes the game state every 3 seconds during the playing phase. However, this created a challenge: if a player made an attack, the UI would refresh shortly after, potentially overwriting local optimistic updates. I solved this by using React refs (`attackInProgressRef`) to prevent concurrent attack requests and by ensuring that after an attack, we immediately refresh the view rather than waiting for the next poll cycle.

### Component Structure Decisions

To speed up the UI development process, I used AI-based assistance, mainly for generating layout ideas and organizing components. In previous projects, AI tools often gave me a single huge component, but this time I made a conscious effort to structure the application properly. I split the UI into multiple reusable components: `GameBoard`, `BoardGrid`, `BoardCell`, `ShipPlacement`, `ShipSelector`, `OrientationToggle`, `PlayerBoards`, `GameLog`, and more.

This modular approach made it easier to debug issues, test individual components, and maintain the codebase as the project grew. Each component has a clear responsibility, making it easier to understand the codebase and make changes without affecting unrelated functionality.

### Ship Placement - The Most Complex Feature

The ship placement phase turned out to be the most technically challenging part of the frontend. It required implementing several interconnected features: visual board state management, real-time validation, hover previews, fleet tracking, and orientation toggling.

**The Validation Challenge:**
I had to validate ship placements in real-time as the user hovered over the board. This required checking:
- Boundary conditions (ship fits in grid)
- Overlap detection (no overlapping ships)
- Adjacency rules (ships can't touch, including diagonally)

The adjacency check was particularly tricky - for each cell a ship would occupy, I had to check all 8 surrounding cells. This validation ran on every mouse move, which initially caused performance issues.

**Performance Optimization:**
The hover validation was running on every mouse move, recalculating ship coordinates and checking adjacency for all 8 surrounding cells. This caused performance issues, especially on slower devices. I optimized this by:
- Using `useCallback` to memoize validation functions
- Only recalculating when necessary (ship size, orientation, or board state changed)
- Optimizing the adjacency check to exit early when invalid placement is found

**State Synchronization Issues:**
The local board state (a 10×10 boolean array) had to stay in sync with the `placedShips` array. If a player placed a ship, both the visual board and the ships list needed to update atomically. This required careful state management to prevent inconsistencies.

**Edge Cases:**
Handling edge cases like ships placed at the very edge of the board (where some adjacent cells don't exist) required careful boundary checking in the validation logic. I had to ensure the validation didn't try to check cells outside the board boundaries.

### Why Tailwind CSS Was the Right Choice

I also decided to use Tailwind CSS. At first, I chose it mainly out of curiosity, since I had only recently started learning it. But as the project grew, I realized Tailwind was actually a strong strategic choice for this type of interface.

**Key Benefits I Discovered:**

* **Grid Layout Simplicity:** Building the essential 10×10 Battleship grid was so much easier with Tailwind. Its built-in utilities, like `grid` and `grid-cols-10`, saved me from having to write complex, manual CSS.

* **Responsive Design:** Getting my design to be responsive was way faster and cleaner. I just used simple prefixes like `sm:` and `md:` instead of writing out long, complicated `@media` queries.

* **Performance:** I loved how Tailwind automatically purges unused CSS. Only the styles I actually used made it into the final build, so my bundle size was significantly smaller.

* **Design Consistency:** Using Tailwind made it easy to keep my design consistent. By sticking to the same design tokens for spacing, colors, and typography, everything looked uniform and polished across my entire app.

### State Management Challenges

Managing the game state on the frontend required careful coordination with the backend API. I created a centralized `ApiService` class for all HTTP requests, which helped with consistent error handling and type safety.

**The Polling Problem:**
During gameplay, I needed to poll the backend every 3 seconds to check for game state updates. However, this created challenges:
- The UI might show outdated information between polls
- Polling might refresh state while a user is making an attack (race conditions)
- Unnecessary API calls when nothing has changed

I mitigated these issues by:
- Immediately refreshing state after user actions (attacks, ship placements)
- Using React refs (`attackInProgressRef`) to prevent concurrent operations
- Only polling during the active gameplay phase

**Race Condition Prevention:**
To prevent race conditions, I used React refs to track when an attack is in progress. If a user clicks multiple cells rapidly, only the first click is processed, and subsequent clicks are ignored until the first request completes.

**Future Improvement:** A better solution would be to implement WebSockets or Server-Sent Events (SSE) for real-time updates, eliminating the need for polling and providing instant state synchronization.

### Technical Challenges & Solutions

**Challenge 1: Player ID Confusion**

**Problem:** Initially, I was confusing `currentPlayerId` (whose turn it is) with the actual player viewing the interface. This caused attacks to be attributed to the wrong player.

**Solution:** I separated these concerns:
- `currentPlayerId` from game state = whose turn it is
- `playerId` prop passed to components = which player is viewing
- Used `playerView.self.playerId` from the API response to verify identity

**Challenge 2: Coordinate System Mismatch**

**Problem:** The backend uses 0-based coordinates internally, but the frontend needed to display 1-based coordinates to users (A1, B2, etc.). This caused confusion when debugging.

**Solution:** 
- Backend API accepts and returns 0-based coordinates
- Frontend displays coordinates as 1-based in the UI (row labels 1-10, column labels A-J)
- Created helper functions to convert between display coordinates and API coordinates
- Added clear comments explaining the coordinate system

**Challenge 3: Game Log Initialization**

**Problem:** The game log was being initialized multiple times when the component re-rendered, causing duplicate "Welcome" messages.

**Solution:** Used a ref (`initialisedLogRef`) to track whether the log has been initialized, ensuring the welcome message only appears once per game session.

**Challenge 4: CORS and HTTPS Certificate Issues**

**Problem:** During development, the backend runs on HTTPS with a self-signed certificate. Browsers block these requests, and CORS configuration was initially incorrect.

**Solution:**
- Configured CORS properly on the backend to allow requests from the frontend origin
- Added error handling in the API service to provide clear messages about certificate issues
- Documented the need to accept the self-signed certificate in the browser
- Added fallback error messages explaining how to resolve certificate errors

**Challenge 5: Type Safety Across Frontend and Backend**

**Problem:** Ensuring that TypeScript types in the frontend match the actual API responses from the backend. Mismatches could cause runtime errors.

**Solution:**
- Created a centralized `types/api.ts` file with all API-related types
- Used these types consistently across components and the API service
- Regularly verified types match backend DTOs during development

---

### ✅ Current Status

The core frontend is fully functional and provides a complete gameplay experience. Players can place ships with real-time validation, attack the opponent's board, see game state updates, and track progress through the game log. The UI provides clear visual indicators for hits, misses, ship placements, and sunk ships.

The game flow is smooth, with proper validation preventing invalid moves and clear messaging when errors occur. The UI provides immediate visual feedback for all user actions, making the game feel responsive and polished.

**Known Limitations:**
- State synchronization relies on polling rather than real-time updates (WebSockets would be better)
- No offline support or local storage for game state
- Single-page application (no routing between different views)
- No animation for ship placement or attacks (could be added for better UX)

The next logical step, currently in progress, is to implement unit tests to ensure the stability and correctness of the game logic, particularly around state management and API integration.

### 🔮 Future Plans

As a plan for the future, I plan to create a way to play against the computer. This will require implementing AI logic for ship placement and attack strategies, which will add a new dimension to the game and make it playable even when a second human player isn't available.
