<img width="1774" height="887" alt="Modern snake game showcase banner" src="https://github.com/user-attachments/assets/4282b9e4-fe8a-427a-a40e-3af8a1d35ef6" />
# Browser-Snake-Game
A small browser game I built as a hobby, inspired by the classic Snake game on the Nokia 3310. I kept the simple, familiar gameplay and added browser-friendly controls and features.
Project overview
The player steers a snake around a 25 × 25 grid, eats food to grow and increase the score, and tries to avoid the walls and the snake’s own body. The game runs in the browser and draws the board with the HTML Canvas API.

Project type: Hobby project
Built with: HTML, CSS, JavaScript, Canvas, and browser localStorage
Play: [[https://drive.google.com/file/d/12TOVXGHjownqbf2WU0DWmtFMBkx7LgLc/view?usp=drive_link]]
Source: This repository
Features
- Keyboard controls using the arrow keys or WASD
- On-screen direction buttons for smaller screens
- Pause and resume using the button or Space bar
- Restart controls
- Live score and high-score display
- High score saved in the browser with localStorage
- Collision detection for walls and the snake’s body
- Responsive page layout
Controls
Action	Controls
Move	Arrow keys or W, A, S, D
Pause or resume	Space bar or Pause button
Mobile movement	On-screen arrow buttons
Restart	Restart button


How it works
The game board is divided into a fixed grid. On each game tick, JavaScript updates the snake’s direction and position, checks for food and collisions, and redraws the canvas. When the snake eats food, it grows and the score increases. The best score is stored in localStorage, so it remains available in the same browser.
What I focused on
I wanted to preserve the quick, recognizable feel of the Nokia-era Snake game while making it easy to play on a modern browser. That meant supporting both keyboard and touch-style controls, giving players a way to pause or restart, and keeping the score visible during play.
What I learned
- Drawing and updating a game with the Canvas API
- Managing game state and a timed update loop
- Handling keyboard and button input
- Detecting collisions on a grid
- Saving a small piece of player data with localStorage
- Adapting a simple desktop game for smaller screens
Run it locally
1. Download or clone this repository.
2. Open the game’s HTML file in a modern web browser.
3. Use the keyboard or on-screen buttons to play.
No build step or extra libraries are required.
Possible next improvements
- Add a start screen and selectable difficulty or speed
- Add sound effects and a mute control
- Improve accessibility with clearer focus states and labels
- Handle the edge case where no empty grid cells remain for food
This is an independent hobby project inspired by the classic Nokia 3310 Snake game. It is not an official Nokia product.

Game Link:  https://drive.google.com/file/d/12TOVXGHjownqbf2WU0DWmtFMBkx7LgLc/view?usp=drive_link

