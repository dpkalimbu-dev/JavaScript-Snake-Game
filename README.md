#🐍 JavaScript Snake Game:

A classic retro Snake game built using Vanilla JavaScript and HTML5 Canvas. The game features smooth movement, randomized food generation, and collision detection.

🔗 [[Live Demo](https://dpkalimbu-dev.github.io/JavaScript-Snake-Game/)]

#🚀 Features:

- Grid-based Movement: Precise movement using a defined unitSize.
- Dynamic Scoring: The score increases as the snake eats food, and the length of the snake grows.
- Game Over Logic: Includes wall collision and self-collision detection.
- Responsive Controls: Smooth direction changes using keyboard arrow keys.
- Reset Capability: Instantly restart the game without refreshing the page.

#🛠️ Technical Breakdown:

Canvas Rendering:

The game uses the 2d context of the HTML5 Canvas. The board is repainted every 150ms via the nextTick function to create the animation effect.

Snake Logic:

The snake is stored as an array of objects, where each object represents a coordinate {x, y}.

- Moving: A new "head" is added to the front of the array (unshift), and the "tail" is removed (pop).
- Eating: When the head coordinates match the food coordinates, the pop() step is skipped, making the snake longer.

Random Food Generation:

The createFood function ensures the food is always placed perfectly within the grid by rounding the random coordinate to the nearest multiple of the unitSize:
Math.round((Math.random() _ (max - min) + min) / unitSize) _ unitSize

#🎮 How to Play:

- Open the index.html file in any modern web browser.
- Use Arrow Keys to control the snake's direction:

↑ Up
↓ Down
← Left
→ Right

- Eat the red food to grow and increase your score.
- Avoid hitting the walls or your own body, or it's Game Over!
- Press the Reset button to try again.

#📁 Project Structure:

- index.html - The game board and score display.
- style.css - Styling for the canvas and game container.
- script.js - The core game logic.
