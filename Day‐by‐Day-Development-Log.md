## Day 1 - November 27: Use Case & Planning

Today I focused on understanding the game requirements and mapping out the gameplay workflow. I admit I used the internet to look at similar projects, but I did this to see what features they had and to understand what I should consider from the start. For now, we have the following basic plan that I will try to create before the deadline:

### Requirements Defined

**Basic Game Flow:**
1. Player opens the Battleship game in a browser
2. Game displays a 10×10 grid for both Player 1 and Player 2
3. Each player manually places their ships (sizes: 5, 4, 3, 3, and 2) on their board
4. Player clicks the Start button to begin the game
5. **Turn-based gameplay:**
   * Current player selects a cell on the opponent's grid to attack
   * Game checks if the attack is a hit or miss
   * Both players' boards update with hits/misses
   * Board visibility changes when switching players to hide the opponent's board
6. Game continues until all ships of one player are sunk
7. Win message displays for the winning player

---

## Days 2-4 - November 28-30: Backend Implementation

These three days were dedicated to building the backend structure and implementing the core game logic. 

### What Was Accomplished
- ✅ Complete backend structure
- ✅ Ship placement functionality
- ✅ Attack mechanics
- ✅ Game state tracking

### Challenges & Solutions
**Challenge:** Determining the optimal code structure  
**Approach:** Used the use case diagram as the foundation and spent time architecting before coding

**Current Status:** The API is functional but needs refactoring for better readability and maintainability.

### Next Steps
- Improve code structure and documentation
- Simplify complex sections for better understanding
- Prepare for frontend integration

---

## What's Next?
Stay tuned for frontend development updates!