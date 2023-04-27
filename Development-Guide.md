## Code Structure
The codebase for the Minesweeper game is organized into several modules and files that handle different aspects of the game logic, user interface, and data management. The main modules and their responsibilities are as follows:

- Store: Global state management entity. It's initial shape and starting data is:
```
{
  game: [],
  board: [],
  mines: 0,
  flags: 0,
  isWinner: false,
  isLoser: false,
  didLose: false
}
```

***Keep in mind the implementation of Redux Toolkit***

## UML Class diagram