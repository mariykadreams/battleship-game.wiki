
# Battleship Game Architecture Documentation

> **Note:** For the development journey, challenges, and learnings, see [day-by-day log](https://github.com/mariykadreams/battleship-game/wiki/Day‐by‐Day-Development-Log))

This document describes the technical architecture of the Battleship game application, including both backend and frontend components.

The backend of the project is built using .NET with an ASP.NET Core Web API, following a traditional controller-based MVC structure for better organization. It uses the built-in dependency injection system and relies on an in-memory ConcurrentDictionary to store game state as an MVP solution.

On the frontend, the project uses React with TypeScript for strong typing, powered by Vite as the build tool and development server. Styling is handled using Tailwind CSS, and SweetAlert2 is used to provide user notifications and alerts.

## Backend Architecture

### Project Structure

```
backend/Battleship.API/
├── Controllers/          # API endpoints
├── Models/              # Domain models
├── Services/            # Business logic
├── Contracts/           # DTOs and mappings
│   ├── Requests/       # Request DTOs
│   ├── Responses/       # Response DTOs
│   └── Mapping/        # Model-to-DTO converters
└── Results/            # Return value types
```

### Domain Models

**Core Models:**
- `Coordinate` - Record struct representing board coordinates (0-based, immutable)
- `Ship` - Represents a ship with size, coordinates, and hit tracking
- `Board` - Manages ship placement and attack resolution
- `PlayerState` - Tracks a player's board and status
- `GameState` - Manages overall game state, turns, and winner

**Key Design Decisions:**
- `Coordinate` is a record struct for immutability and performance
- `HashSet<Coordinate>` used for O(1) lookups (hits, misses, occupied cells)
- `sealed` classes prevent unintended inheritance
- `IReadOnlyCollection` for public properties prevents external modification

### API Endpoints

**RESTful API Design:**
- `POST /api/games` - Create a new game
- `GET /api/games/{id}` - Get game state
- `GET /api/games/{id}/players/{playerId}` - Get player's view
- `POST /api/games/{id}/ships` - Place ships for a player
- `POST /api/games/{id}/start` - Start the game
- `POST /api/games/{id}/attacks` - Make an attack

**Request/Response DTOs:**
All API communication uses Data Transfer Objects (DTOs) to separate domain models from API contracts:
- `CreateGameRequest` / `GameStateResponse`
- `PlaceShipsRequest` / `GameStateResponse`
- `AttackRequest` / `AttackResponse`
- `PlayerViewResponse` - Contains filtered view for a specific player

### Service Layer

**GameService:**
- Singleton service managing all game operations
- Thread-safe operations using `lock` statements with `game.SyncRoot`
- In-memory storage using `ConcurrentDictionary<Guid, GameState>`
- Handles game creation, ship placement, attacks, and state queries

**Key Operations:**
- `CreateGame()` - Creates new game with two players
- `PlaceShips()` - Validates and places ships for a player
- `StartGame()` - Begins gameplay after both players place ships
- `Attack()` - Resolves attacks and manages turn switching
- `GetPlayerView()` - Returns filtered view hiding opponent's ships

### Validation & Business Rules

**Ship Placement Rules:**
- Fleet must match exactly `[5, 4, 3, 3, 2]` (one of each size)
- Ships cannot overlap
- Ships cannot be adjacent (including diagonally)
- Ships must fit entirely within 10×10 grid
- Coordinates are 0-based internally

**Attack Rules:**
- Players can only attack on their turn
- Cannot attack same coordinate twice
- Turn switches after each attack (unless game ends)
- Game ends when all ships of one player are sunk

### Thread Safety

- Each game has a `SyncRoot` object for locking
- All state-modifying operations are wrapped in `lock` statements
- Prevents race conditions when multiple requests arrive simultaneously
- Acceptable performance for turn-based game (not high-frequency trading)

---

## Frontend Architecture

### Project Structure

```
frontend/src/
├── components/         # React components
├── services/           # API service
├── types/              # TypeScript type definitions
├── hooks/              # Custom React hooks
└── App.tsx             # Root component
```

### Component Architecture

**Component Hierarchy:**

```
App.tsx (Root)
├── PlayerNameInput.tsx
├── ShipPlacement.tsx
│   ├── ShipSelector.tsx
│   ├── OrientationToggle.tsx
│   ├── BoardGrid.tsx
│   │   └── BoardCell.tsx
│   └── PlacedShipsList.tsx
└── GameBoard.tsx
    ├── PlayerBoards.tsx
    │   └── BoardGrid.tsx
    │       └── BoardCell.tsx
    ├── GameLog.tsx
    └── BoardLegend.tsx
```

**Component Responsibilities:**

**Core Game Components:**
- `App.tsx` - Manages game phases and orchestrates flow
- `GameBoard.tsx` - Main gameplay container, handles attacks and polling
- `PlayerBoards.tsx` - Displays both boards with visibility rules

**Board Components:**
- `BoardGrid.tsx` - Renders 10×10 grid using CSS Grid
- `BoardCell.tsx` - Individual cell with click handlers and visual states
- `BoardLegend.tsx` - Visual legend for cell states

**Ship Placement Components:**
- `ShipPlacement.tsx` - Complex component managing placement logic
- `ShipSelector.tsx` - Ship selection UI
- `OrientationToggle.tsx` - Horizontal/vertical toggle
- `PlacedShipsList.tsx` - Shows placement progress

**UI Components:**
- `GameLog.tsx` - Attack history with timestamps
- `PlayerNameInput.tsx` - Name entry form

**Custom Hooks:**
- `useResetShipPlacementOnPlayerChange.ts` - Resets state on player switch

### Game Phase Management

The application uses a **phase-based state machine** with four phases:

1. **`names`** - Players enter names
2. **`placement-player1`** - Player 1 places ships
3. **`placement-player2`** - Player 2 places ships
4. **`playing`** - Active gameplay

Phase transitions are managed in `App.tsx` using React's `useState`. Each transition requires:
- API call to update backend state
- Refresh game state from backend
- Conditional logic to determine next phase

### State Management Strategy

**Hybrid Approach:**
- **Server State:** Game state from backend API (in `App.tsx`)
- **Local UI State:** Component-specific state (hover, selected ships, etc.)
- **Derived State:** Computed from server state (`isMyTurn`, etc.)

**State Flow:**
1. User action triggers API call via `ApiService`
2. Backend processes request and returns updated state
3. Frontend updates local state
4. Components re-render with new state
5. Polling keeps state synchronized (every 3 seconds during gameplay)

### API Integration

**ApiService Class:**
Centralized service handling all HTTP communication:
- Consistent error handling via `fetchWithErrorHandling` helper
- Type-safe requests/responses using TypeScript types
- Centralized base URL configuration
- Handles CORS and SSL certificate issues

**API Methods:**
- `createGame()` - Creates new game
- `getGame()` - Fetches game state
- `getPlayerView()` - Gets filtered player view
- `placeShips()` - Submits ship placements
- `startGame()` - Starts gameplay
- `attack()` - Makes attack request

### Ship Placement Logic

**Local State Management:**
- `board` - 10×10 boolean array tracking occupied cells
- `placedShips` - Array of placed ship placements
- `hoveredCell` - Current mouse position for preview
- `selectedShipIndex` - Currently selected ship from fleet
- `orientation` - Horizontal or vertical

**Validation Logic:**
- Boundary checks (ship fits in grid)
- Overlap detection (no overlapping ships)
- Adjacency checks (ships cannot touch, including diagonally)
- Fleet validation (exactly `[5, 4, 3, 3, 2]`)

**Hover Preview System:**
- Calculates ship coordinates on mouse move
- Validates placement in real-time
- Highlights valid placements (green)
- Shows nothing for invalid placements

### Data Flow

**Ship Placement Flow:**
1. User selects ship and orientation
2. User hovers over board → validation runs
3. User clicks cell → ship added to local state
4. User clicks "Place All Ships" → API call
5. Backend validates and stores placements
6. Frontend refreshes game state
7. Phase transitions if both players ready

**Attack Flow:**
1. User clicks opponent's cell
2. `attackInProgressRef` prevents concurrent attacks
3. API call with player ID and target coordinate
4. Backend validates turn and resolves attack
5. Frontend receives `AttackResponse`
6. Game state refreshed immediately
7. UI updates with hit/miss indicators
8. Turn switches or game ends

**Polling Strategy:**
- Polls every 3 seconds during `playing` phase
- Immediately refreshes after user actions
- Uses refs to prevent race conditions
- Only polls when game is active

### Type Safety

**TypeScript Types:**
- Centralized types in `types/api.ts`
- Types match backend DTOs exactly
- Compile-time type checking
- Runtime validation where needed

**Type Definitions:**
- `GameStateResponse` - Full game state
- `PlayerViewResponse` - Filtered player view
- `AttackRequest` / `AttackResponse` - Attack data
- `PlaceShipsRequest` - Ship placement data
- `Coordinate` - Coordinate structure

### Styling Architecture

**Tailwind CSS:**
- Utility-first CSS framework
- Grid system: `grid grid-cols-10` for 10×10 board
- Responsive design: `sm:`, `md:` prefixes
- Design tokens: Consistent spacing, colors, typography
- PurgeCSS: Removes unused styles in production

**Visual Indicators:**
- **Blue cells:** Player's own ships
- **Red cells:** Hits on opponent's board
- **White/Gray cells:** Misses on opponent's board
- **Green highlight:** Valid ship placement preview
- **Disabled state:** Already-attacked cells


## Known Limitations

### Backend
- In-memory storage (lost on restart)
- No authentication
- No rate limiting
- Single server (no horizontal scaling)

### Frontend
- Polling instead of real-time updates
- No offline support
- No local storage persistence
- Single-page app (no routing)