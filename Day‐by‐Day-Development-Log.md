# Battleship Game Development Log: November 27 - December 5

## Day 1 - November 27: Use Case & Planning 🎯

Today's focus was on understanding the core game requirements and mapping out the **Gameplay Workflow**. I consulted similar projects online to ensure I was considering necessary features from the outset.

### Requirements Defined

**Basic Game Flow:**

1.  Player opens the Battleship game in a browser.
2.  Game displays a **10×10 grid** for both Player 1 and Player 2.
3.  Each player manually places their ships (sizes: **5, 4, 3, 3, and 2**) on their board.
4.  Player clicks the **Start button** to begin the game.
5.  **Turn-based gameplay:**
    * Current player selects a cell on the opponent's grid to attack.
    * Game checks if the attack is a **hit or miss**.
    * Both players' boards update with hits/misses.
    * Board visibility changes when switching players to hide the opponent's board.
6.  Game continues until all ships of one player are sunk.
7.  A **Win message** displays for the winning player.

---

## Days 2-4 - November 28-30: Backend Implementation ⚙️

These three days were dedicated to building the backend structure and implementing the core game logic.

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

---

## Days 5-9 - December 1-5: Frontend Implementation 💻

These days were focused on building the frontend interface for the Battleship game. This phase turned out to be one of the most challenging parts of the project. Early on, I faced several issues—for example, my currentPlayer and playerId values were being sent incorrectly from the frontend to the backend, which caused the wrong player to be identified as the attacker. I also encountered other technical bugs along the way.

To speed up the UI development process, I used AI-based assistance, mainly for generating layout ideas and organizing components. In previous projects, AI tools often gave me a single huge component, but this time I made a conscious effort to structure the application properly. I split the UI into multiple reusable components, which will make the project more maintainable in the long term.

I also decided to use Tailwind CSS. At first, I chose it mainly out of curiosity, since I had only recently started learning it. But as the project grew, I realized Tailwind was actually a strong strategic choice for this type of interface. Its utility classes made it much easier to build and adjust the grid-based layout required for the game.

Why Tailwind CSS Was the Right Choice:

* For me, building the essential 10 × 10 Battleship grid was so much easier with Tailwind. Its built-in utilities, like grid and grid-cols-10, saved me from having to write complex, manual CSS.
* Getting my design to be responsive was way faster and cleaner, too. I just used simple prefixes like sm: and md: instead of writing out long, complicated @media queries.
* I also loved how Tailwind automatically purges unused CSS. Only the styles I actually used made it into the final build, so my bundle size was significantly smaller, and my site loaded fast
* Finally, using Tailwind made it easy to keep my design consistent. By sticking to the same design tokens for spacing, colors, and typography, everything looked uniform and polished across my entire app.



---

### ✅ Current Status

The core frontend is functional, allowing players to place ships, attack the opponent's board, and see the game state update. The next logical step, currently in progress, is to implement unit tests to ensure the stability and correctness of the game logic. Also as a plan for the future, I plan to create a way of play agains computer 