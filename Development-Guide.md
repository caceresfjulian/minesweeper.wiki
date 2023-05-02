## Code Structure
The codebase for the Minesweeper game is organized into several modules and files that handle different aspects of the game logic, user interface, and data management. The main modules and their responsibilities are as follows:

### 1. Store (./store.ts - TypeScript file)
Global state management entity. Here's its shape and initial data:
```
{
  board: {
    game: [],
    board: [],
    mines: 0,
    flags: 0,
    isWinner: false,
    isLoser: false,
    didLose: false,
    initTime?: string;
  }
}
```
The whole global state is inside the property _board_, because it simplified the implementation. But decoupling those values is a must in the future. Let's describe each of them:
* game: 2D matrix representing each tile of the game board. It's populated with 0 when the game starts and, as the user uncover tiles or mark them with flags, the values change to 1 or 2. 
* board: 2D matrix containing the mines (as 'x') and proximity values for each position (as numbers).
* mines: The number of mines in the board. Currently it's related to the board size provided by the user. When the size is 5, there are 8 mines; size 8, 20 mines; size 16, 40 mines. 
* flags: The number of flags in the board.
* isWinner: Boolean determining the winning status. 
* isLoser: Boolean determining the losing status. When the user clicks on a mine, this is set to __true__ and a modal shows up in the screen. If the user clicks on __Keep playing__, goes back to false.
* didLose: Boolean set to true when the user loses for the first time. Helps controlling the timer and record saving. 
* initTime: String containing the game session start time in ISO format. Useful for calculating the duration of the session.

### 2. Util functions (./src/utils)
The most important of them are:
* createBoard: Takes two arguments, a number as the board size and a number as the amount of mines, and returns a 2D matrix with mines in random positions (as 'x') and values around them (as numbers). First, it stores the coordinates of each mine and then populates the board with proximity numbers. 
```
function createBoard(board_size?: number, mines?: number): Board
```
* revealNeighbors: Takes four arguments: the coordinates of a tile, a 2D matrix as a board, a 2D matrix as the game's interface status, and a set of visited coordinates. It's a recursive function because, for each 0 value found in the board near to the given coordinate, wil be executed again. During the development phase, the function used to cause a stack overflow, but, with the implementation of the __visited__ set as caching technique, it worked great. 
```
const revealNeighbors: ([y, x]: Coordinates, board: Board, game: Board, visited?: Set<string>) => (string | number)[][]
```
* countCoincidences: Takes two arguments, a matrix and a target (number or string), and returns the number of coincidences. It uses reduce, the array method, with a starting value of 0. It's time complexity is o(n^2) due to the nested loop used by the reduce method. Because it's executed with every left click over a tile for calculating the winning, an alternative less time consuming would be better.  
```
const countCoincidences: (matrix: Board, target: number | string) => number
```
* createMatrix: Takes one argument, a number representing the size of the matrix, and returns a 2D array full of 0. It's used for creating __game__ and __board__.
```
const countCoincidences: (matrix: Board, target: number | string) => number
```

### 3. Board Slice (./src/features/board/boardSlice.ts)
According to the Redux Toolkit structure, here's centralized the definition of the reducers, initial state, and actions. Dispatching the actions through the reducer is the only method of updating the global state. Here are the app's actions:
- createGame: Updates the game state with a 2D matrix, the board state with another 2D matrix and the initTime.
- revealTile: Updates the game state.
- updateGame: Updates the game state and evaluates if the game was winned. 
- loseGame: Updates the isWinner, isLoser and didLose states.
- addFlag: Updates the game and flags states.
- removeFlag: Updates the game and flags states.
- resetGame: Updates the whole state to the initial one. 
- keepPlaying: Updates the isLoser state.

### 4. Components (./src/components/)
All of them are function components and, by using react-redux hooks, they consume and update the global store. Some of them, still have inline styles, but they will be removed soon for improving maintainability and modularity.

## UML Class diagram
![Minesweeper class diagram](https://user-images.githubusercontent.com/47955341/235008546-7035e033-af1f-46b1-b45b-498f63c9e335.png)


Because the dominant paradigm in React apps is not OOP, this illustration might be just an oversimplification. Still, I found it useful to explain what's going on behind the game.
