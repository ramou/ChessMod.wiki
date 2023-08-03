# Finish the Board Hierarchy:
Quantum Entangled Chessboard class
The development of a Quantum Entangled Chessboard class, with crafting that involves an ender pearl and any existing chessboard. The outcome should be a new quantum entangled chessboard identical to the one used in the crafting process.

**1. Crafting the Quantum Entangled Chessboard**

* Task: Design and implement crafting mechanics that require an ender pearl and any given 
    chessboard.

**2. Initiating Entanglement**

* Task: Develop a functionality that enables a user to right-click while sneaking on another 
    quantum entangled chessboard that has been placed.
* Outcome: This action should establish a link between the held chessboard and the state of the 
    placed chessboard.

**3. Interactivity Post-Placement**

* Task: Ensure that once the quantum entangled chessboard is placed, it mirrors and interacts 
    based on the state of the originally placed (linked) chessboard.
    
**4. Breaking Entanglement**

* Task: Define and implement the conditions under which the entanglement is broken.
* Outcome: If either of the entangled chessboards is broken, the entanglement must be severed 
    and the process repeated to re-establish it.

# Event Handling and GUI Normalization in Quantum Entangled Chessboard Class
Evaluate and implement the best method for forwarding events, normalizing GUI code, and managing chunk loading for the Quantum Entangled Chessboard class.

**1. Event Forwarding**

* Task: Assess the feasibility of forwarding all the events related to the Quantum Entangled Chessboard class.
* Outcome: Determine the most efficient method to handle these events - direct forwarding, internal delegation, or another technique.

**2. GUI Code Normalization**

* Task: Work towards normalizing the GUI code for the chessboard interface.
* Outcome: Develop a routine such as getActualBoard() that will streamline the GUI code and improve the user experience.

**3. Chunk Loading Strategy**

* Task: Determine the necessity and practicality of loading the chunk of the actual board when remote. Explore the implications if this isn't done.
* Outcome: Formulate an efficient chunk loading strategy that suits the Quantum Entangled Chessboard's operations.

**4. Remote Chunk Loading**

* Task: Investigate if cycling through chessboards could keep many remote chunks loaded. Understand the potential effects and benefits.

**5. Managing Multiple Users**

* Task: Devise a mechanism to handle potential issues when multiple people are viewing the remote board. Evaluate whether the chosen event handling method addresses these issues.

**6. Handling Broken GUI**

* Task: Define what happens when someone is interacting with the GUI and the chessboard block is broken.
* Outcome: Develop robust error handling to manage this situation without disrupting the user's experience.
Additional Task: Determine the behavior when a remote block is broken, and incorporate that into the system.

# Tournament Board and Ranking system:

Implement a chessboard using diamond and obsidian, instead of iron and coal, capable of tracking the game lifecycle, player actions, and displaying player rankings.

**1. Chessboard Material Change**

* Task: Alter the crafting recipe for the chessboard to use diamond and obsidian instead of iron and coal.

**2. Game Lifecycle Tracking**

* Task: Implement functionality to track and display the current state of the game, including: Unassigned, Waiting for Player to Join, Waiting to Start, Playing, and Done. Update Elo scores and ranking updates, if the player is losing, winning, or stalemate
* Outcome: The board should track the two players, their chosen side, and the current board state, allowing for transitions between these game states.

**3. State Transition Guarantees**

* Task: Establish time constraints for game actions such as making a move, claiming victory or a draw, rescinding a challenge, and resetting the board.
* Outcome: Configurable timings that act as guarantees for state transitions in a tournament setting. This timing configuration should be modifiable as per game rules.

**4. Board Breaking Rules**

* Task: Define and implement the rule that breaking a board clears its state and nullifies any ongoing tournament.

**5. Player Interaction and Game Initiation**

* Task: Set up the mechanism where a player initiates a game by picking a side. The second player also picks a side and the first player either accepts or rejects based on the right player. Implement a rule where white can withdraw before their first move without penalty.

**6. Ranking Board Crafting**

* Task: Develop a shaped crafting recipe for the ranking board.
Crafting Pattern:
```
a|c|a
a|c|a
.|b|.
```
Where 'a' is any wood plank, 'c' is any chessboard and 'b' is a stick.

**7. Ranking Board Placement and Interaction**

* Task: Allow the ranking board to be placed like a sign. On interaction, it should display a GUI with all Elo ranked players on the server, showing name, rank, and number of games played, ordered by rank.

# Chess Wrench
Implement a tool, named "Chess Wrench", which allows for resetting and repositioning the chessboard.

**1. Tool Design**

* Task: Sketch and model the visual appearance of the Chess Wrench. Aim for a design that visually communicates the tool's function.

**2. Tool Crafting**

* Task: Define a crafting recipe for the Chess Wrench, balancing resource requirements to make it accessible yet not trivial to obtain.

**3. Reset Functionality**

* Task: Develop code allowing the Chess Wrench to reset the chessboard to its initial state when used.

**4. Reposition Functionality**

* Task: Develop code allowing the Chess Wrench to reposition the chessboard. This should involve deciding how the user will select the new position and how the board is moved.

**5. User Interaction**

* Task: Define and implement how the player will interact with the Chess Wrench, focusing on ease of use and intuitiveness. Its important to map out the mehcanics of both rotation and resetting, maybe one hit turns the table around and 2 hits reset?

# Bauhaus Chess pieces
Implement Bauhaus-styled chess pieces and provide a mechanism for players to switch between 2D and 3D piece sets.

**1. Design Chess Pieces**

* Task: Sketch and create 3D models of the Bauhaus chess pieces for both 2D and 3D representation. Ensure the pieces clearly represent the traditional roles (King, Queen, Rook, etc.) while adhering to the Bauhaus aesthetic.

**2. Implement Chess Pieces in Game**

* Task: Convert the 3D models into game assets and implement them into the game. The models should fit the existing game board and mesh well with other game elements.

**3. Piece Set Switch Mechanism**

* Task: Design and implement a user-friendly mechanism for players to switch between 2D and 3D chess pieces sets. This could be a menu option, an in-game object, or another solution.

